# syntax=docker/dockerfile:1.4
# Build like:
#   just build intelligen/v2.0.4_nv-cuda12_weights
#   just build intelligen/v2.0.4_nv-cuda12_weights --variant no-weights
#
# IntelliFold v2.0.4 (4e420db, 2026-06-23) on the vendored AlphaFold 3 JAX engine.
# jax[cuda12] ships its CUDA libraries; the base image matches upstream AF3 docker.
# Weights: intellifold_v2.pt is downloaded, converted to AF3 .bin.zst, and the
# PyTorch checkpoint plus the CPU torch used for conversion are discarded in that
# same layer so they are not stored in the image.

ARG GIT_REPO=https://github.com/IntelliGen-AI/IntelliFold.git
ARG GIT_REF=4e420db7482b4f50dbb86800ff710ee4ec7c7b7b
ARG DOWNLOAD_WEIGHTS=true

FROM nvidia/cuda:12.6.3-base-ubuntu24.04

ARG GIT_REPO
ARG GIT_REF
ARG DOWNLOAD_WEIGHTS

LABEL org.opencontainers.image.source=https://github.com/Australian-Protein-Design-Initiative/containers
LABEL org.opencontainers.image.url="${GIT_REPO}"
LABEL org.opencontainers.image.documentation="https://github.com/IntelliGen-AI/IntelliFold"
LABEL org.opencontainers.image.title="IntelliFold"
LABEL org.opencontainers.image.description="IntelliFold v2.0.4 biomolecular structure prediction on the AlphaFold 3 JAX engine (CUDA 12), with converted IntelliFold-v2 weights"
LABEL org.opencontainers.image.licenses="Apache-2.0"
LABEL org.opencontainers.image.revision="${GIT_REF}"
LABEL org.opencontainers.image.version="v2.0.4"
LABEL org.opencontainers.image.base.name="docker.io/nvidia/cuda:12.6.3-base-ubuntu24.04"
LABEL org.opencontainers.image.base.digest="sha256:6b3201183858bad08441837f5a5efc2c75290135cc25fcc87d9ff763190cfd09"
LABEL org.opencontainers.image.usage="docker run --gpus all --rm -v \$(pwd):/work -w /work ghcr.io/australian-protein-design-initiative/containers/intelligen:v2.0.4_nv-cuda12_weights intellifold predict /opt/intellifold/examples/fold_input.json --output-dir /work/out -- --norun_data_pipeline"
LABEL org.australian-protein-design-initiative.image.platforms="linux/amd64"

ENV DEBIAN_FRONTEND=noninteractive \
    LANG=C.UTF-8 \
    LC_ALL=C.UTF-8 \
    PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    UV_COMPILE_BYTECODE=1 \
    UV_LINK_MODE=copy \
    UV_PROJECT_ENVIRONMENT=/opt/intellifold/venv \
    PATH="/hmmer/bin:/opt/intellifold/venv/bin:${PATH}" \
    XLA_FLAGS="--xla_gpu_enable_triton_gemm=false" \
    XLA_PYTHON_CLIENT_PREALLOCATE=true \
    XLA_CLIENT_MEM_FRACTION=0.95 \
    INTELLIFOLD_MODEL_DIR=/weights/intellifold \
    NVIDIA_VISIBLE_DEVICES=all \
    NVIDIA_DRIVER_CAPABILITIES=compute,utility

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# git is required for AF3's CMake FetchContent. gcc/g++/make/zlib build HMMER and AF3.
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update --quiet \
    && apt-get install --yes --quiet --no-install-recommends \
        ca-certificates \
        python3.12 \
        python3.12-dev \
        git \
        wget \
        curl \
        gcc \
        g++ \
        make \
        patch \
        zlib1g-dev \
        zstd \
    && rm -rf /var/lib/apt/lists/*

COPY --from=ghcr.io/astral-sh/uv:0.9.24 /uv /uvx /bin/

RUN uv venv --python python3.12 "${UV_PROJECT_ENVIRONMENT}"

WORKDIR /app

RUN git init /app \
    && git -C /app remote add origin "${GIT_REPO}" \
    && git -C /app fetch --depth 1 origin "${GIT_REF}" \
    && git -C /app checkout FETCH_HEAD \
    && git -C /app config --global --add safe.directory /app

# HMMER 3.4 with AF3's jackhmmer --seq_limit patch (vendored with the engine).
# eddylab.org does not support HTTPS; the GitHub tarball is not recommended for building.
RUN mkdir -p /hmmer_build /hmmer \
    && wget http://eddylab.org/software/hmmer/hmmer-3.4.tar.gz --directory-prefix /hmmer_build \
    && (cd /hmmer_build && echo "ca70d94fd0cf271bd7063423aabb116d42de533117343a9b27a65c17ff06fbf3  hmmer-3.4.tar.gz" | sha256sum --check) \
    && (cd /hmmer_build && tar zxf hmmer-3.4.tar.gz && rm hmmer-3.4.tar.gz) \
    && (cd /hmmer_build && patch -p0 < /app/third_party/alphafold3/docker/jackhmmer_seq_limit.patch) \
    && (cd /hmmer_build/hmmer-3.4 && ./configure --prefix /hmmer) \
    && (cd /hmmer_build/hmmer-3.4 && make -j"$(nproc)") \
    && (cd /hmmer_build/hmmer-3.4 && make install) \
    && (cd /hmmer_build/hmmer-3.4/easel && make install) \
    && rm -rf /hmmer_build \
    && jackhmmer -h >/dev/null \
    && nhmmer -h >/dev/null \
    && hmmsearch -h >/dev/null \
    && hmmbuild -h >/dev/null \
    && hmmalign -h >/dev/null

# Vendored AlphaFold 3 is not its own git checkout; pin the version the IntelliFold
# README documents (v3.0.3) so setuptools_scm does not walk up into /app.
# --frozen installs the uv.lock tree. libcifpp/abseil/dssp are fetched at build time.
RUN --mount=type=cache,target=/root/.cache/uv \
    SETUPTOOLS_SCM_PRETEND_VERSION=3.0.3 \
    uv sync --project /app/third_party/alphafold3 --frozen --no-editable --no-dev \
    && build_data

# pyproject.toml is 2.0.4; __init__.py was left at 2.0.3 on the v2.0.4 tag.
RUN sed -i "s/__version__ = '2.0.3'/__version__ = '2.0.4'/" /app/intellifold/__init__.py \
    && uv pip install --python "${UV_PROJECT_ENVIRONMENT}/bin/python" /app \
    && intellifold --version \
    && intellifold --help >/dev/null

# Default --model-dir to the baked-in weights unless the caller overrides it.
# Insert before a standalone `--` so the flag is not passed through to AlphaFold 3.
RUN cat > /opt/intellifold/venv/bin/intellifold <<'EOF'
#!/bin/bash
set -euo pipefail
args=("$@")
if [[ "${1:-}" == "predict" ]]; then
  has_model_dir=0
  split=${#args[@]}
  for i in "${!args[@]}"; do
    case "${args[$i]}" in
      --model-dir|--model-dir=*) has_model_dir=1 ;;
      --)
        split=$i
        break
        ;;
    esac
  done
  if [[ "${has_model_dir}" -eq 0 ]]; then
    args=("${args[@]:0:${split}}" --model-dir=/weights/intellifold "${args[@]:${split}}")
  fi
fi
exec /opt/intellifold/venv/bin/python -m intellifold.cli "${args[@]}"
EOF
RUN chmod 755 /opt/intellifold/venv/bin/intellifold

# Download intellifold_v2.pt (~3.4 GB) and convert it to the AF3 JAX weights in
# this single layer. The checkpoint stays on a cache mount; CPU torch lives only
# in a temporary venv that is removed before the layer is committed.
RUN --mount=type=cache,target=/root/.cache/intellifold \
    --mount=type=cache,target=/root/.cache/uv \
    <<'EOS'
set -euxo pipefail
mkdir -p /weights/intellifold
if [ "${DOWNLOAD_WEIGHTS}" = "true" ]; then
  PT="/root/.cache/intellifold/intellifold_v2.pt"
  PT_URL="https://huggingface.co/intelligenAI/intellifold/resolve/main/intellifold_v2.pt"
  PT_SHA256="8ee1c03344a94c8d3408f9579b3869f791701b7945e23255331d44fb7cc41aaa"
  PT_BYTES=3401386544
  if [ ! -s "${PT}" ] || [ "$(stat -c%s "${PT}")" != "${PT_BYTES}" ]; then
    wget --tries=20 --retry-connrefused --timeout=60 --continue \
      --progress=dot:giga -O "${PT}.partial" "${PT_URL}"
    mv "${PT}.partial" "${PT}"
  fi
  echo "${PT_SHA256}  ${PT}" | sha256sum -c -
  uv venv --python python3.12 /tmp/convert-venv
  uv pip install --python /tmp/convert-venv/bin/python numpy zstandard 'ml_dtypes'
  uv pip install --python /tmp/convert-venv/bin/python 'torch==2.7.1' \
    --index-url https://download.pytorch.org/whl/cpu
  PYTHONPATH=/app /tmp/convert-venv/bin/python /app/convert_ifv2_to_jax.py \
    --schema /app/intellifold/af3_schema.pkl \
    --v2-pt "${PT}" \
    --out-dir /weights/intellifold
  rm -rf /tmp/convert-venv
  mv /weights/intellifold/intfold_fourier.npz /weights/intellifold/intellifold_v2_fourier.npz
  ln -sfn intellifold_v2_fourier.npz /weights/intellifold/intfold_fourier.npz
  python - <<'PY'
import pathlib
import numpy as np
import zstandard
root = pathlib.Path("/weights/intellifold")
blob = root / "intellifold_v2.bin.zst"
fourier = root / "intellifold_v2_fourier.npz"
if blob.stat().st_size < 1_000_000_000:
    raise SystemExit(f"converted weights unexpectedly small: {blob.stat().st_size}")
with blob.open("rb") as fh:
    zstandard.ZstdDecompressor().stream_reader(fh).read(64)
emb = np.load(fourier)
if emb["weight"].shape != (256,) or emb["bias"].shape != (256,):
    raise SystemExit(f"unexpected Fourier shapes: {emb['weight'].shape} {emb['bias'].shape}")
print(f"weights ok: {blob.stat().st_size} bytes")
PY
  chmod -R a+rX /weights
else
  echo "Skipping weight download (DOWNLOAD_WEIGHTS=${DOWNLOAD_WEIGHTS}); mount converted weights at /weights/intellifold"
  chmod a+rwx /weights/intellifold
fi
ln -sfn /weights /models
ln -sfn /weights/intellifold /app/model_v2
EOS

# Example AF3 JSON (MSAs and templates included) so --norun_data_pipeline works offline.
RUN mkdir -p /opt/intellifold/examples \
    && wget --tries=10 --timeout=60 --progress=dot:giga \
      -O /opt/intellifold/examples/fold_input.json \
      https://huggingface.co/intelligenAI/intellifold/resolve/main/fold_input.json \
    && echo "f8f3a34a75e5c9656210e30b89c19f59a000fda044cdb727fc14d3d0b2d8a9ce  /opt/intellifold/examples/fold_input.json" | sha256sum -c - \
    && chmod a+r /opt/intellifold/examples/fold_input.json

RUN cat > /README.md <<'EOF'
# IntelliFold

[IntelliFold](https://github.com/IntelliGen-AI/IntelliFold) v2.0.4 biomolecular
structure prediction, running IntelliFold-v2 weights on the vendored AlphaFold 3
JAX engine (Apache-2.0, v3.0.3).

## Provenance

- Source: https://github.com/IntelliGen-AI/IntelliFold.git @ v2.0.4
  (`4e420db7482b4f50dbb86800ff710ee4ec7c7b7b`, 2026-06-23)
- Base image: nvidia/cuda:12.6.3-base-ubuntu24.04
- Python 3.12 venv at `/opt/intellifold/venv` (uv). `jax[cuda12]==0.9.1` bundles
  its own CUDA libraries.
- HMMER 3.4 at `/hmmer` with AlphaFold 3's jackhmmer `--seq_limit` patch
- Code checkout: `/app`

## Weights

`/weights/intellifold` (`/models` is a symlink to `/weights`; `/app/model_v2`
points at the same directory). `intellifold predict` uses this path unless you
pass `--model-dir`.

When built with `DOWNLOAD_WEIGHTS=true` (default), the image contains the
converted JAX weights only:

- `intellifold_v2.bin.zst` — converted from `intellifold_v2.pt` by
  `convert_ifv2_to_jax.py` during the image build
- `intellifold_v2_fourier.npz` — v2 Fourier embedding (`intfold_fourier.npz` is a symlink)

The PyTorch checkpoint and the CPU torch install used to convert it are not
kept in the image. AlphaFold 3's own parameters are not included.

`_no-weights` images leave `/weights/intellifold` empty. Mount a directory that
already contains those two files, or a writable directory and let the first run
download the pre-converted files from Hugging Face:

```bash
docker run --gpus all --rm \
  -v /path/to/intellifold_weights:/weights/intellifold \
  -v "$(pwd)":/work -w /work \
  ghcr.io/australian-protein-design-initiative/containers/intelligen:v2.0.4_nv-cuda12_no-weights \
  intellifold predict input.json --output-dir /work/out -- --norun_data_pipeline
```

## Usage

The bundled example JSON already contains MSAs and templates. Skip the data pipeline:

```bash
docker run --gpus all --rm \
  -v "$(pwd)":/work -w /work \
  ghcr.io/australian-protein-design-initiative/containers/intelligen:v2.0.4_nv-cuda12_weights \
  intellifold predict /opt/intellifold/examples/fold_input.json \
  --output-dir /work/out \
  -- --norun_data_pipeline
```

Search MSAs yourself by mounting AlphaFold 3 genetic databases (not included;
`fetch_databases.sh` in the upstream AlphaFold 3 tree) and passing `--db_dir`:

```bash
docker run --gpus all --rm \
  -v /path/to/af3_databases:/databases \
  -v "$(pwd)":/work -w /work \
  ghcr.io/australian-protein-design-initiative/containers/intelligen:v2.0.4_nv-cuda12_weights \
  intellifold predict /work/fold_input.json \
  --output-dir /work/out \
  -- --db_dir=/databases
```

Optional physical steering (slower; one extra XLA compile per target):

```bash
intellifold predict /opt/intellifold/examples/fold_input.json \
  --output-dir /work/out \
  -- --norun_data_pipeline --steering
```

Flags after `--` are passed to AlphaFold 3 (`--num_diffusion_samples=5`,
`--norun_data_pipeline`, `--db_dir`, `--steering`). Run `intellifold predict --help`.

The first prediction of each input size compiles XLA and is slow. Persist the
cache across runs:

```bash
docker run --gpus all --rm \
  -v /path/to/jax_cache:/root/.cache/intellifold \
  -v "$(pwd)":/work -w /work \
  ghcr.io/australian-protein-design-initiative/containers/intelligen:v2.0.4_nv-cuda12_weights \
  intellifold predict /opt/intellifold/examples/fold_input.json \
  --output-dir /work/out \
  -- --norun_data_pipeline
```

Requires an NVIDIA GPU with compute capability 8.0+ (Ampere or newer) for the
default cuDNN flash attention. On capability 7 GPUs, override
`XLA_FLAGS=--xla_disable_hlo_passes=custom-kernel-fusion-rewriter` and consider
`--flash xla`.
EOF

WORKDIR /work

CMD ["intellifold", "--help"]
