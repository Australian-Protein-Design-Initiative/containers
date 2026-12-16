# syntax=docker/dockerfile:1.4
# Protenix at upstream commit 85767b8 (v2.0.0-14-g85767b8, 2026-09-21), for amd64 with
# CUDA 13.3. Blackwell-capable replacement for ../2026-09-21_85767b8_weights, which is on
# CUDA 12.6 and cannot run on an RTX PRO 6000 / RTX 5090 (sm_120) at all: sm_120 needs a
# toolchain of at least 12.8, and upstream's pinned torch==2.7.1 (cu126) carries no sm_120
# kernels. Derived from the arm64 CUDA 13 build ../2026-09-21_85767b8_nv-cuda13-arm64_weights.
#
# Differences from the CUDA 12.6 amd64 build, and why:
#
#  - Base is nvidia/cuda:13.3.0-cudnn-devel-ubuntu24.04 rather than 12.6.3/ubuntu22.04. nvcc
#    is still needed for the Protenix fast layer-norm kernel / DeepSpeed.
#  - torch comes from download.pytorch.org/whl/cu130 rather than the upstream cu126 pin, so
#    torch, torchvision, torchaudio and triton are taken out of requirements.txt and installed
#    from that index first.
#  - cuequivariance-ops-torch-cu12 is swapped for its cu13 build, to match the CUDA 13 runtime.
#  - The fused layer-norm is rebuilt with sm_120 in its architecture list (see the end of this
#    file). Upstream builds it for sm_70 to sm_100 only, which is the specific thing that fails
#    on a Blackwell workstation card.
#
# Unlike the arm64 sibling this keeps upstream's gemmi pin: that override exists only because
# gemmi has no aarch64 wheel, and amd64 wheels are published for the pinned version.
#
# Build like:
#   just build protenix/2026-09-21_85767b8_nv-cuda13_weights --pull

ARG GIT_REPO=https://github.com/bytedance/Protenix.git
ARG GIT_REF=85767b811c40ed46e73a9b39519cf6bfca8701ba
ARG DOWNLOAD_WEIGHTS=true

FROM nvidia/cuda:13.3.0-cudnn-devel-ubuntu24.04

ARG GIT_REPO
ARG GIT_REF
ARG DOWNLOAD_WEIGHTS
# protenix-v2.pt on the ByteDance CDN returns 403 outside China
# (github.com/bytedance/Protenix/issues/296). If the CDN download fails, this URL is tried.
# Override with --build-arg PROTENIX_V2_WEIGHT_URL=... if the default mirror is unavailable.
ARG PROTENIX_V2_WEIGHT_URL=https://huggingface.co/nickrb/protenij/resolve/main/protenix-v2.pt
ARG PROTENIX_V2_SHA256=8f931f9774a396b67033d0e58628e1834f4a1448165e04254b40a780b0c0d599
# cu130 = compiled against CUDA 13.0, forward-compatible with the 13.3 runtime above
ARG TORCH_VERSION=2.13.0
ARG TORCH_INDEX_URL=https://download.pytorch.org/whl/cu130

LABEL org.opencontainers.image.source=https://github.com/Australian-Protein-Design-Initiative/containers
LABEL org.opencontainers.image.url="${GIT_REPO}"
LABEL org.opencontainers.image.title="Protenix (CUDA 13 / Blackwell)"
LABEL org.opencontainers.image.description="Protenix (bytedance/Protenix @ 85767b8) biomolecular structure prediction"
LABEL org.opencontainers.image.licenses="Apache-2.0"
LABEL org.opencontainers.image.revision="${GIT_REF}"
LABEL org.opencontainers.image.version="2026-09-21_85767b8_nv-cuda13"
LABEL org.opencontainers.image.base.name="docker.io/nvidia/cuda:13.3.0-cudnn-devel-ubuntu24.04"
LABEL org.australian-protein-design-initiative.image.platforms="linux/amd64"

ARG DEBIAN_FRONTEND=noninteractive
SHELL ["/bin/bash", "-lc"]

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates \
      curl \
      wget \
      bzip2 \
      git \
      g++ \
      gcc \
      libc6-dev \
      make \
      postgresql \
      hmmer \
      kalign \
    && rm -rf /var/lib/apt/lists/*

ENV CUDA_HOME=/usr/local/cuda \
    LC_ALL=C.UTF-8 \
    LANG=C.UTF-8 \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1 \
    CUTLASS_PATH=/opt/cutlass \
    PROTENIX_ROOT_DIR=/weights/protenix \
    MAMBA_ROOT_PREFIX=/opt/conda \
    MAMBA_NO_BANNER=1

RUN curl -Ls https://micro.mamba.pm/api/micromamba/linux-64/latest | \
    tar -xj -C /usr/local/bin --strip-components=1 bin/micromamba

# Protenix requires Python>=3.11
RUN --mount=type=cache,target=/opt/conda/pkgs \
    micromamba create -y -n protenix -c conda-forge python=3.11 && \
    micromamba clean -a -y

ENV PATH=/opt/conda/envs/protenix/bin:${PATH}

WORKDIR /app

RUN git clone "${GIT_REPO}" /app && \
    git checkout "${GIT_REF}"

# torch first so packages that import it at build time (deepspeed) can find it
RUN --mount=type=cache,target=/root/.cache/pip \
    set -euxo pipefail; \
    pip install --upgrade pip wheel setuptools; \
    pip install --index-url "${TORCH_INDEX_URL}" "torch==${TORCH_VERSION}" torchvision torchaudio; \
    grep -vE '^(torch|torchvision|torchaudio|triton)==' requirements.txt \
      | sed 's/^cuequivariance-ops-torch-cu12/cuequivariance-ops-torch-cu13/' > /tmp/requirements-cuda13.txt; \
    grep -q '^cuequivariance-ops-torch-cu13' /tmp/requirements-cuda13.txt; \
    pip install -r /tmp/requirements-cuda13.txt; \
    pip install --no-deps .; \
    protenix --help >/dev/null

RUN git clone --depth 1 -b v3.5.1 https://github.com/NVIDIA/cutlass.git /opt/cutlass

# curl with a stall guard here, where the CUDA 12 siblings use a bare `wget -q`: the
# volces.com checkpoint host regularly accepts the connection and then trickles nothing,
# and wget's --timeout does not recover from that (observed: zero bytes for 20+ minutes
# with --tries=20 --timeout=60). --speed-limit/--speed-time aborts a transfer that drops
# below 10 kB/s for 60 s so --retry can start a fresh connection, and -C - resumes the
# partial file rather than restarting it.
# Protenix expects checkpoints under ${PROTENIX_ROOT_DIR}/checkpoint and data caches under
# ${PROTENIX_ROOT_DIR}/common (configs/configs_inference.py, configs/configs_data.py).
# URLs come from protenix.web_service.dependency_url; downloads keep the CDN path layout
# (checkpoint/*, common/*) and land in a build cache mount; the staging steps below
# copy them into the image.
RUN --mount=type=cache,target=/root/.cache/protenix \
    set -euxo pipefail; \
    mkdir -p "${PROTENIX_ROOT_DIR}"; \
    if [ "${DOWNLOAD_WEIGHTS}" = "true" ]; then \
      python -c 'from protenix.web_service.dependency_url import URL; [print(u) for u in URL.values()]' | \
      while read -r url; do \
        relpath="${url#*://}"; relpath="${relpath#*/}"; \
        cache="/root/.cache/protenix/${relpath}"; \
        dest="${PROTENIX_ROOT_DIR}/${relpath}"; \
        mkdir -p "$(dirname "${cache}")" "$(dirname "${dest}")"; \
        if [ ! -s "${cache}" ]; then \
          if ! curl -fsSL --retry 20 --retry-delay 5 --retry-all-errors --connect-timeout 30 --speed-limit 10240 --speed-time 60 -C - -o "${cache}" "${url}"; then \
            if [ "$(basename "${url}")" = "protenix-v2.pt" ] && curl -fsSL --retry 20 --retry-delay 5 --retry-all-errors --connect-timeout 30 --speed-limit 10240 --speed-time 60 -C - -o "${cache}" "${PROTENIX_V2_WEIGHT_URL}"; then \
              :; \
            else \
              rm -f "${cache}"; echo "Failed to download ${url}" >&2; exit 8; \
            fi; \
          fi; \
        fi; \
        if [ "$(basename "${url}")" = "protenix-v2.pt" ]; then \
          echo "${PROTENIX_V2_SHA256}  ${cache}" | sha256sum -c - || { rm -f "${cache}"; exit 9; }; \
        fi; \
      done; \
    else \
      echo "Skipping Protenix weight download (DOWNLOAD_WEIGHTS=${DOWNLOAD_WEIGHTS})"; \
    fi

# The weights are copied into the image in several steps rather than one. As a single
# ~26 GB layer the blob upload to ghcr.io never commits: both `docker buildx --push` and
# a plain `docker push` transferred the whole layer and then restarted it from zero,
# twice each, while a 7 GB layer in the sibling chai-1 image pushes first time. The two
# ESM checkpoints are ~11 GB each and dominate, so they get a layer apiece.
RUN cat >/usr/local/bin/stage-protenix-weights <<'EOF' && chmod +x /usr/local/bin/stage-protenix-weights
#!/bin/bash
# Copy downloaded Protenix weights from the build cache into the image. $1 is an
# extended regex matched against each file's basename; pass "exclude" as $2 to invert it.
set -euo pipefail
[ "${DOWNLOAD_WEIGHTS}" = "true" ] || exit 0
python -c 'from protenix.web_service.dependency_url import URL; [print(u) for u in URL.values()]' |
while read -r url; do
  relpath="${url#*://}"; relpath="${relpath#*/}"
  if basename "${relpath}" | grep -Eq "$1"; then
    match=yes
  else
    match=no
  fi
  # `grep -q && continue` as the last statement of a branch trips `set -e`, hence the flag.
  if [ "${2:-include}" = "exclude" ]; then
    [ "${match}" = "no" ] || continue
  else
    [ "${match}" = "yes" ] || continue
  fi
  dir="$(dirname "${PROTENIX_ROOT_DIR}/${relpath}")"
  mkdir -p "${dir}"
  cp "/root/.cache/protenix/${relpath}" "${PROTENIX_ROOT_DIR}/${relpath}"
  # Set the mode here, not with one `chmod -R /weights` at the end: a recursive chmod
  # after the last staging step copies every weight up into one more 26 GB layer.
  chmod a+rX "${dir}" "${PROTENIX_ROOT_DIR}/${relpath}"
done
EOF

RUN --mount=type=cache,target=/root/.cache/protenix \
    stage-protenix-weights '^esm2_t36_3B_UR50D\.pt$'

RUN --mount=type=cache,target=/root/.cache/protenix \
    stage-protenix-weights '^esm2_t36_3B_UR50D_ism\.pt$'

RUN --mount=type=cache,target=/root/.cache/protenix \
    stage-protenix-weights '^esm2_t36_3B_UR50D(_ism)?\.pt$' exclude

RUN set -eux; \
    chmod a+rX /weights; \
    if [ "${DOWNLOAD_WEIGHTS}" != "true" ]; then chmod a+rwx "${PROTENIX_ROOT_DIR}"; fi; \
    ln -sfn /weights /models

RUN cat > /README.md <<'EOF'
# Protenix

[Protenix](https://github.com/bytedance/Protenix) - a trainable PyTorch reproduction of AlphaFold 3
(protein, nucleic acid and ligand structure prediction).

## Provenance

- Source: https://github.com/bytedance/Protenix.git @ 85767b811c40ed46e73a9b39519cf6bfca8701ba
  (v2.0.0-14-g85767b8, 2026-09-21)
- Installed into `/app` (micromamba env `protenix`, Python 3.11, torch 2.13.0+cu130, amd64)
- CUTLASS v3.5.1 at `/opt/cutlass` (`CUTLASS_PATH`)

## Weights

`PROTENIX_ROOT_DIR=/weights/protenix` (`/models` is a symlink to `/weights`).

- `_weights` images: all checkpoints listed in `protenix.web_service.dependency_url`
  are baked in under `/weights/protenix/checkpoint` (protenix-v2, v1.0.0 base models,
  v0.5.0 models, ESM2-3B / ISM), plus data caches under `/weights/protenix/common`
  (CCD components, PDB clusters, release-date caches).
- `_no-weights` images: Protenix downloads missing files to `$PROTENIX_ROOT_DIR` on first use.
  Under Apptainer, bind a writable directory there, or point `PROTENIX_ROOT_DIR` elsewhere:

  ```bash
  apptainer exec --nv -B /path/to/protenix_data:/weights/protenix protenix.sif protenix pred ...
  ```

## Usage

```bash
docker run --gpus all -it --rm -v "$(pwd)":/work -w /work \
  ghcr.io/australian-protein-design-initiative/containers/protenix:2026-09-21_85767b8_nv-cuda13_weights \
  protenix pred -i /app/examples/example.json -o ./output -n protenix-v2
```

Run `protenix --help` / `protenix pred --help` for options. Example inputs are in `/app/examples`.
EOF

# The fused layer-norm extension is JIT-built for sm_70 to sm_100 only, so on an RTX PRO 6000
# or RTX 5090 (sm_120) it fails at the first call with "no kernel image is available". Add
# sm_120 to its architecture list and rebuild it (nvcc is enough, no GPU is needed at build
# time). sm_121 is left to the arm64 sibling: it is GB10, which is aarch64 only.
RUN set -euxo pipefail; \
    LN=/opt/conda/envs/protenix/lib/python3.11/site-packages/protenix/model/layer_norm; \
    sed -i 's/^\(\s*\)("100", "100"),/&\n\1("120", "120"),/' "${LN}/torch_ext_compile.py"; \
    grep -q '("120", "120")' "${LN}/torch_ext_compile.py"; \
    rm -f "${LN}/fast_layer_norm_cuda_v2.so"; \
    cd /; python -c "import protenix.model.layer_norm.layer_norm"; \
    test -f "${LN}/fast_layer_norm_cuda_v2.so"

CMD ["protenix", "--help"]
