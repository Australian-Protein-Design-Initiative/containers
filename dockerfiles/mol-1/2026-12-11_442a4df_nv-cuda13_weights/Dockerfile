# syntax=docker/dockerfile:1
# just build mol-1/2026-12-11_442a4df_nv-cuda13_weights --variant weights
FROM ubuntu:24.04@sha256:b70dd3c4c01054b2d52f59986b17a9b070612a0a8eee1bc8a8dde885bd120e18 AS data
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update && apt-get install -y --no-install-recommends aria2 ca-certificates
ARG DOWNLOAD_WEIGHTS=true
RUN --mount=type=cache,target=/downloads/mol-1,sharing=locked <<'DATA'
set -eu
mkdir -p /data/checkpoint
case "$DOWNLOAD_WEIGHTS" in
    false) exit 0 ;;
    true) ;;
    *) exit 1 ;;
esac
cd /downloads/mol-1
base=https://mol-1-release.oss-cn-shanghai.aliyuncs.com
aria2c -c -x 12 -s 12 --file-allocation=none --auto-file-renaming=false \
    --console-log-level=warn --summary-interval=30 -Z \
    "$base/common.tar.gz" "$base/search_database.tar.gz" "$base/checkpoint/mol-1-base.pt"
sha256sum -c - <<'SUMS'
f6f953dac716bf89b46799738c85f5e0d4626e0cc905bb805a161671fd5cf898  common.tar.gz
66cf966d64c9f346e55f9d2121d47ebb1d046a88e93437c149e91d3fdfbcf57d  search_database.tar.gz
d5b83a86884aa6870565b1a249e8f13c232dfc6dfa311089ab0c7868212b6bd6  mol-1-base.pt
SUMS
tar -xzf common.tar.gz -C /data
tar -xzf search_database.tar.gz -C /data
cp mol-1-base.pt /data/checkpoint/
test -s /data/common/components.cif
test -s /data/search_database/pdb_seqres_20261001.fasta
DATA

FROM nvidia/cuda:13.0.2-devel-ubuntu24.04@sha256:5dc1bca23d05bd37b011be68ec470c03b403a5da07ec3a86e41af9470e9d0cc6

LABEL org.opencontainers.image.source=https://github.com/Australian-Protein-Design-Initiative/containers
LABEL org.opencontainers.image.description="Mol-1 biomolecular structure prediction" \
      org.opencontainers.image.usage="mol --help"

# Keep nvcc, Python headers and Ninja for the first-run LayerNorm build.
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
        ca-certificates curl git g++ hmmer kalign libxrender1 libxext6 ninja-build python3-dev python3-venv

ENV PATH="/opt/venv/bin:${PATH}" \
    MOL_ROOT_DIR=/weights/mol-1
WORKDIR /opt/mol-1
ARG GIT_REPO=https://github.com/molence/Mol-1.git
ARG GIT_REF=442a4df50f0b299c52dc89d0fd30491cae39f0a8
RUN git clone "${GIT_REPO}" . && git checkout --detach "${GIT_REF}" && rm -rf .git

RUN --mount=type=cache,target=/root/.cache/pip \
    python3 -m venv /opt/venv && pip install -e '.[cuda]' && pip check && mol --help

RUN --mount=from=data,source=/data,target=/mnt/data \
    mkdir -p "$MOL_ROOT_DIR" && cp -a /mnt/data/. "$MOL_ROOT_DIR/" && ln -s /weights /models

RUN cat > /README.md <<'README'
# Mol-1

Biomolecular structure prediction with CUDA 13, built from
https://github.com/molence/Mol-1/tree/442a4df50f0b299c52dc89d0fd30491cae39f0a8

Run the container with --gpus all. Use 'mol --help' to list commands
and 'mol doctor' to inspect the environment. The first GPU run compiles
a CUDA extension and needs a writable home directory.

The weights image includes inference data and the base checkpoint.
For no-weights, mount a prepared directory at /weights/mol-1 with
common/, search_database/ and checkpoint/mol-1-base.pt inside it,
or set MOL_ROOT_DIR to its location. See docs/data_sources.md in
/opt/mol-1 for the upstream archives. Training data is excluded.
README

CMD ["mol", "--help"]
