# syntax=docker/dockerfile:1.4
# Build like:
#   just build esmfold2.1/3.5.1_nv-cuda13_arm64_fast_weights
#   docker buildx build -t esmfold2.1:3.5.1_nv-cuda13_arm64_fast_weights -f Dockerfile .
# Skip weight download (~26 GB model + CCD pickle):
#   just build esmfold2.1/3.5.1_nv-cuda13_arm64_fast_weights --variant no-weights
#
# ESM 3.5.1 (0e49787c701f63416d39b0007a2ee4269e740620) with CUDA 13 / PyTorch 2.11 cu130, linux/arm64 (for example DGX Spark GB10, sm_121). FlashAttention is built from source for sm_80/90/100/120 plus sm_121. esm gates its triton dependency to x86_64, so triton==3.6.0 is installed explicitly.
# Bakes in biohub/ESMFold2.1-Fast (single-sequence, self-contained checkpoint (~26 GB)). ESMC is bundled in the checkpoint.
# Sibling image: esmfold2.1:3.5.1_nv-cuda13_arm64_full_weights
# ccd.pkl is fetched from biohub/ESMFold2 (~0.4 GB; not shipped with ESMFold2.1).

ARG GIT_REPO=https://github.com/Biohub/esm.git
ARG GIT_REF=v3.5.1
ARG DOWNLOAD_WEIGHTS=true
ARG BASE_IMAGE=nvidia/cuda:13.0.1-cudnn-devel-ubuntu24.04

FROM ${BASE_IMAGE}

ARG GIT_REPO
ARG GIT_REF
ARG DOWNLOAD_WEIGHTS

LABEL org.opencontainers.image.source=https://github.com/Australian-Protein-Design-Initiative/containers
LABEL org.opencontainers.image.url="${GIT_REPO}"
LABEL org.opencontainers.image.documentation="https://github.com/Biohub/esm/tree/v3.5.1#esmfold2"
LABEL org.opencontainers.image.licenses="MIT"
LABEL org.opencontainers.image.revision="${GIT_REF}"
LABEL org.opencontainers.image.version="3.5.1"
LABEL org.opencontainers.image.base.name="docker.io/nvidia/cuda:13.0.1-cudnn-devel-ubuntu24.04"
LABEL org.opencontainers.image.base.digest="sha256:6fd95f7235f228fc7cff6f45d7b2d16ed93bddff4e80a94288731c6c7cea81d7"
LABEL org.australian-protein-design-initiative.image.platforms="linux/arm64"

ENV DEBIAN_FRONTEND=noninteractive \
    LANG=C.UTF-8 \
    LC_ALL=C.UTF-8 \
    PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1 \
    VIRTUAL_ENV=/opt/venv \
    PATH="/opt/venv/bin:${PATH}" \
    CUDA_HOME=/usr/local/cuda \
    HF_HOME=/weights/huggingface \
    HUGGINGFACE_HUB_CACHE=/weights/huggingface/hub \
    HF_HUB_ENABLE_HF_TRANSFER=1 \
    HF_XET_HIGH_PERFORMANCE=1 \
    ESMCFOLD_CCD_PATH=/weights/esmfold2.1/ccd.pkl \
    NVIDIA_VISIBLE_DEVICES=all \
    NVIDIA_DRIVER_CAPABILITIES=compute,utility

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates \
      curl \
      git \
      python3 \
      python3-dev \
      python3-venv \
      build-essential \
      pkg-config \
      libxrender1 \
      libxext6 \
      libsm6 \
      libglib2.0-0 \
      libgomp1 \
    && rm -rf /var/lib/apt/lists/* \
    && ln -sf /usr/bin/python3 /usr/bin/python \
    && python3 -c 'import sys; assert sys.version_info >= (3, 12), sys.version'

RUN --mount=type=cache,target=/root/.cache/uv \
    curl -LsSf https://astral.sh/uv/install.sh | sh \
    && . "$HOME/.local/bin/env" \
    && uv venv --python /usr/bin/python3 --no-python-downloads "${VIRTUAL_ENV}"

WORKDIR /app

RUN git clone --depth 1 --branch "${GIT_REF}" "${GIT_REPO}" .

# PyTorch 2.11 CUDA 13 wheels (esm 3.5.1 requires torch>=2.11 and pins triton==3.6
# on x86_64). The fused / cueq extras were removed in 3.4.2; a plain install
# provides the Triton fused backend. cuequivariance is no longer a dependency.
# No aarch64 flash_attn wheel. Build 2.7.4.post1 from source, including sm_121
# (GB10). That release's setup.py stops at sm_120, so the gencode is patched in.
# FORCE_BUILD stops setup.py downloading a prebuilt sm_80/sm_90 wheel.
ENV TORCH_CUDA_ARCH_LIST="8.0;8.6;9.0;10.0;12.0;12.1+PTX" \
    FLASH_ATTN_CUDA_ARCHS="80;86;90;100;120;121" \
    FLASH_ATTENTION_FORCE_BUILD=TRUE \
    MAX_JOBS=8

RUN --mount=type=cache,target=/root/.cache/pip \
    --mount=type=cache,target=/root/.cache/uv <<'EOF'
set -eu
. "$HOME/.local/bin/env"
uv pip install torch==2.11.0 'triton==3.6.0' --index-url https://download.pytorch.org/whl/cu130
uv pip install . hf_transfer huggingface_hub ninja packaging wheel psutil
mkdir -p /tmp/flash-attn-src
curl -fsSL -o /tmp/flash-attn-src/flash_attn-2.7.4.post1.tar.gz \
     https://files.pythonhosted.org/packages/11/34/9bf60e736ed7bbe15055ac2dab48ec67d9dbd088d2b4ae318fd77190ab4e/flash_attn-2.7.4.post1.tar.gz
echo "f03485c9a49a4d68d0733acdcad80ab0e72afa025a777fdc2966ceccf9d51765  /tmp/flash-attn-src/flash_attn-2.7.4.post1.tar.gz" | sha256sum -c -
tar -xzf /tmp/flash-attn-src/flash_attn-2.7.4.post1.tar.gz -C /tmp/flash-attn-src
python - <<'PY'
from pathlib import Path

setup_py = Path("/tmp/flash-attn-src/flash_attn-2.7.4.post1/setup.py")
text = setup_py.read_text()
needle = 'cc_flag.append("arch=compute_120,code=sm_120")\n'
insert = (
    needle
    + '        if bare_metal_version >= Version("12.9") and "121" in cuda_archs():\n'
    + '            cc_flag.append("-gencode")\n'
    + '            cc_flag.append("arch=compute_121f,code=sm_121")\n'
)
if needle not in text:
    raise SystemExit(f"flash-attn setup.py arch block not found in {setup_py}")
if "compute_121" not in text:
    setup_py.write_text(text.replace(needle, insert, 1))
PY
uv pip install --no-build-isolation /tmp/flash-attn-src/flash_attn-2.7.4.post1
rm -rf /tmp/flash-attn-src
EOF

RUN mkdir -p /weights/esmfold2.1 /weights/huggingface \
    && ln -sfn /weights /models

RUN cat > /usr/local/bin/esmfold2 <<'EOF'
#!/usr/bin/env python
"""Fold protein sequences with ESMFold2.1."""

from __future__ import annotations

import argparse
import logging
import os
import sys
from pathlib import Path

logging.basicConfig(level=logging.INFO, format="%(levelname)s: %(message)s", stream=sys.stderr)
log = logging.getLogger("esmfold2")

MODEL_ALIASES = {
    "fast": "biohub/ESMFold2.1-Fast",
    "esmfold2.1-fast": "biohub/ESMFold2.1-Fast",
    "esmfold2-fast": "biohub/ESMFold2.1-Fast",
    "full": "biohub/ESMFold2.1",
    "esmfold2.1": "biohub/ESMFold2.1",
    "esmfold2": "biohub/ESMFold2.1",
    "biohub/esmfold2.1-fast": "biohub/ESMFold2.1-Fast",
    "biohub/esmfold2.1": "biohub/ESMFold2.1",
}


def _resolve_model(name: str) -> str:
    key = name.strip()
    return MODEL_ALIASES.get(key.lower(), key)


def _read_fasta(path: Path) -> list[tuple[str, str]]:
    from Bio import SeqIO

    records = [(rec.id, str(rec.seq).replace(" ", "").replace("\n", "")) for rec in SeqIO.parse(path, "fasta")]
    if not records:
        raise SystemExit(f"no FASTA records in {path}")
    return records


def _write_text(path: str, text: str) -> None:
    if path == "-":
        sys.stdout.write(text)
        if not text.endswith("\n"):
            sys.stdout.write("\n")
        return
    out = Path(path)
    out.parent.mkdir(parents=True, exist_ok=True)
    out.write_text(text)
    log.info("wrote %s", out)


def main() -> None:
    default_model = os.environ.get("ESMFOLD2_DEFAULT_MODEL", "biohub/ESMFold2.1")
    parser = argparse.ArgumentParser(description="ESMFold2.1 structure prediction")
    parser.add_argument("fasta", nargs="?", help="FASTA file (one or more protein chains)")
    parser.add_argument("-s", "--sequence", help="Single amino-acid sequence (chain A)")
    parser.add_argument("-o", "--output", default="pred.cif", help="Output mmCIF path, or - for stdout")
    parser.add_argument(
        "--model",
        default=default_model,
        help=f"Hub id or alias (default: {default_model})",
    )
    parser.add_argument(
        "--backend",
        default="fused",
        choices=["none", "fused", "fast"],
        help="Kernel backend (default: fused). fast adds approximate Triton kernels",
    )
    parser.add_argument("--num-loops", type=int, default=3)
    parser.add_argument("--num-sampling-steps", type=int, default=50)
    parser.add_argument("--seed", type=int, default=0)
    parser.add_argument("--device", default="cuda")
    args = parser.parse_args()

    if args.sequence and args.fasta:
        parser.error("pass either a FASTA file or --sequence, not both")
    if not args.sequence and not args.fasta:
        parser.error("a FASTA file or --sequence is required")

    from esm.models.esmfold2 import (
        ESMFold2InputBuilder,
        EsmFold2Model,
        ProteinInput,
        StructurePredictionInput,
    )

    if args.sequence:
        chains = [("A", args.sequence.strip())]
    else:
        chains = _read_fasta(Path(args.fasta))

    repo = _resolve_model(args.model)
    backend = None if args.backend == "none" else args.backend
    log.info("loading %s on %s (backend=%s)", repo, args.device, backend)
    model = EsmFold2Model.from_pretrained(repo, device=args.device).eval()
    model.set_kernel_backend(backend)

    spi = StructurePredictionInput(
        sequences=[ProteinInput(id=chain_id, sequence=seq) for chain_id, seq in chains]
    )
    result = ESMFold2InputBuilder().fold(
        model,
        spi,
        num_loops=args.num_loops,
        num_sampling_steps=args.num_sampling_steps,
        num_diffusion_samples=1,
        seed=args.seed,
    )
    log.info(
        "pLDDT mean: %.3f  pTM: %.3f  ipTM: %.3f",
        float(result.plddt.mean()),
        float(result.ptm),
        float(result.iptm),
    )
    _write_text(args.output, result.complex.to_mmcif())


if __name__ == "__main__":
    main()
EOF
RUN chmod +x /usr/local/bin/esmfold2 \
    && ln -sfn esmfold2 /usr/local/bin/esmfold2.1

# Variant-specific metadata and weights come after the shared install so full
# and fast builds reuse the FlashAttention layer.
ARG HF_MODEL_REPO=biohub/ESMFold2.1-Fast
ARG HF_MODEL_NAME=ESMFold2.1-Fast

LABEL org.opencontainers.image.title="ESMFold2.1-Fast"
LABEL org.opencontainers.image.description="ESMFold2.1-Fast single-sequence structure prediction (esm 3.5.1) with CUDA 13, fused Triton kernels, FlashAttention, and baked-in biohub/ESMFold2.1-Fast weights"
LABEL org.opencontainers.image.usage="docker run --gpus all --rm -v \$(pwd):/data -w /data esmfold2.1:3.5.1_nv-cuda13_arm64_fast_weights esmfold2 -s MQIFVKTLTGKTITLEVEPSDTIENVKAKIQDKEGIPPDQQRLIFAGKQLEDGRTLSDYNIQKESTLHLVLRLRGG -o ubq.cif"

ENV ESMFOLD2_DEFAULT_MODEL=biohub/ESMFold2.1-Fast

# snapshot_download (not from_pretrained): importing fused Triton kernels needs a GPU.
COPY <<'PY' /tmp/download_weights.py
import os
import shutil
from pathlib import Path

from huggingface_hub import hf_hub_download, snapshot_download

repo_id = os.environ["HF_MODEL_REPO"]
hf_file = os.environ.get("HF_FILE")
if hf_file:
    # One shard per build layer: GHCR returns 504 on a single ~27 GB layer push.
    print(f"Downloading {repo_id}/{hf_file}...")
    print(hf_hub_download(repo_id=repo_id, filename=hf_file, cache_dir="/weights/huggingface/hub"))
    raise SystemExit(0)
print(f"Downloading {repo_id} (remaining small files)...")
path = snapshot_download(repo_id=repo_id, cache_dir="/weights/huggingface/hub")
print(f"Cached {repo_id} -> {path}")

# ESMFold2.1 checkpoints do not ship ccd.pkl. The shared CCD asset stays on the
# original biohub/ESMFold2 repo (same file esm.models.esmfold2.conformers fetches).
ccd = hf_hub_download(repo_id="biohub/ESMFold2", filename="ccd.pkl")
dest = Path("/weights/esmfold2.1/ccd.pkl")
dest.parent.mkdir(parents=True, exist_ok=True)
shutil.copy2(ccd, dest)
print(f"Copied ccd.pkl -> {dest}")
print("Weight download complete")
PY

# Download each safetensors shard in its own layer (~4 GB each). A single ~27 GB
# layer fails to push to GHCR with 504 Gateway Timeout.
RUN --mount=type=cache,target=/root/.cache/huggingface \
    if [ "${DOWNLOAD_WEIGHTS}" = "true" ]; then \
      mkdir -p /weights/huggingface/hub; \
      HF_HOME=/root/.cache/huggingface HF_FILE=model-00001-of-00006.safetensors python /tmp/download_weights.py; \
    fi

RUN --mount=type=cache,target=/root/.cache/huggingface \
    if [ "${DOWNLOAD_WEIGHTS}" = "true" ]; then \
      mkdir -p /weights/huggingface/hub; \
      HF_HOME=/root/.cache/huggingface HF_FILE=model-00002-of-00006.safetensors python /tmp/download_weights.py; \
    fi

RUN --mount=type=cache,target=/root/.cache/huggingface \
    if [ "${DOWNLOAD_WEIGHTS}" = "true" ]; then \
      mkdir -p /weights/huggingface/hub; \
      HF_HOME=/root/.cache/huggingface HF_FILE=model-00003-of-00006.safetensors python /tmp/download_weights.py; \
    fi

RUN --mount=type=cache,target=/root/.cache/huggingface \
    if [ "${DOWNLOAD_WEIGHTS}" = "true" ]; then \
      mkdir -p /weights/huggingface/hub; \
      HF_HOME=/root/.cache/huggingface HF_FILE=model-00004-of-00006.safetensors python /tmp/download_weights.py; \
    fi

RUN --mount=type=cache,target=/root/.cache/huggingface \
    if [ "${DOWNLOAD_WEIGHTS}" = "true" ]; then \
      mkdir -p /weights/huggingface/hub; \
      HF_HOME=/root/.cache/huggingface HF_FILE=model-00005-of-00006.safetensors python /tmp/download_weights.py; \
    fi

RUN --mount=type=cache,target=/root/.cache/huggingface \
    if [ "${DOWNLOAD_WEIGHTS}" = "true" ]; then \
      mkdir -p /weights/huggingface/hub; \
      HF_HOME=/root/.cache/huggingface HF_FILE=model-00006-of-00006.safetensors python /tmp/download_weights.py; \
    fi

# Final layer: remaining small files, ccd.pkl and checks. Downloads write straight
# into /weights/huggingface/hub (not via the BuildKit cache mount), so the
# blob/snapshot symlinks are valid in the image.
# The cache mount only holds HF_HOME (xet chunk cache) to speed up rebuilds.
RUN --mount=type=cache,target=/root/.cache/huggingface \
    set -eux; \
    if [ "${DOWNLOAD_WEIGHTS}" = "true" ]; then \
      export HF_HOME=/root/.cache/huggingface \
             HF_MODEL_REPO="${HF_MODEL_REPO}" \
             HF_MODEL_NAME="${HF_MODEL_NAME}"; \
      mkdir -p /weights/huggingface/hub; \
      python /tmp/download_weights.py; \
      snap=$(ls -d /weights/huggingface/hub/models--biohub--${HF_MODEL_NAME}/snapshots/* | head -1); \
      ln -sfn "${snap}" "/weights/esmfold2.1/${HF_MODEL_NAME}"; \
      test -s /weights/esmfold2.1/ccd.pkl; \
      n=$(ls "${snap}"/model-*.safetensors | wc -l); test "$n" -eq 6; \
      for f in "${snap}"/model-*.safetensors; do test -s "$f"; done; \
      test "$(du -sLb "${snap}" | cut -f1)" -gt 5000000000; \
      find /weights -not -type l ! -perm -o+r -exec chmod a+rX {} +; \
    else \
      echo "Skipping weight download (DOWNLOAD_WEIGHTS=${DOWNLOAD_WEIGHTS}); mount weights at /weights or set HF_HOME"; \
    fi; \
    rm -f /tmp/download_weights.py

# Offline after bake-in so runtime never phones home.
# Set after the download RUN so build-time snapshot_download can still reach the Hub.
ENV HF_HUB_OFFLINE=1 \
    TRANSFORMERS_OFFLINE=1

RUN cat > /README.md <<'EOF'
# ESMFold2.1-Fast

Protein structure prediction with [ESMFold2.1-Fast](https://huggingface.co/biohub/ESMFold2.1-Fast)
from [Biohub/esm](https://github.com/Biohub/esm) 3.5.1.

ESMFold2.1 retrains the confidence head so disordered regions are no longer
scored with overly high pLDDT. Weights outside that head match the ESMFold2
release. The architecture and `esm.models.esmfold2` API are unchanged.

## Provenance

- Source: https://github.com/Biohub/esm.git @ v3.5.1 (0e49787c701f63416d39b0007a2ee4269e740620)
- Weights: `biohub/ESMFold2.1-Fast` (single-sequence, self-contained checkpoint (~26 GB)) under `HF_HOME=/weights/huggingface`
- Also linked at `/weights/esmfold2.1/ESMFold2.1-Fast`
- CCD pickle (from `biohub/ESMFold2`, not shipped with 2.1): `ESMCFOLD_CCD_PATH=/weights/esmfold2.1/ccd.pkl`
- Base image: nvidia/cuda:13.0.1-cudnn-devel-ubuntu24.04
- PyTorch 2.11 (cu130) + Triton 3.6 + fused Triton kernels + FlashAttention 2.7.4 (source build: sm_80, sm_90, sm_100, sm_120, sm_121)
- Sibling image: `esmfold2.1:3.5.1_nv-cuda13_arm64_full_weights`
- Runtime: `HF_HUB_OFFLINE=1` / `TRANSFORMERS_OFFLINE=1` (baked weights; no Hub access required)

## GPU

NVIDIA arm64 GPU with a CUDA 13 driver (580+) and plenty of VRAM (typically 40–80 GB). FlashAttention is compiled for sm_80, sm_90, sm_100, sm_120, and sm_121 (GB10 / DGX Spark).

```bash
docker run --gpus all --rm \
  -v "$(pwd)":/data -w /data \
  ghcr.io/australian-protein-design-initiative/containers/esmfold2.1:3.5.1_nv-cuda13_arm64_fast_weights \
  esmfold2 -s MQIFVKTLTGKTITLEVEPSDTIENVKAKIQDKEGIPPDQQRLIFAGKQLEDGRTLSDYNIQKESTLHLVLRLRGG \
    -o ubq.cif
```

```bash
docker run --gpus all --rm \
  -v "$(pwd)":/data -w /data \
  ghcr.io/australian-protein-design-initiative/containers/esmfold2.1:3.5.1_nv-cuda13_arm64_fast_weights \
  esmfold2 input.fasta --num-loops 20 --num-sampling-steps 100 -o pred.cif
```

`esmfold2.1` is the same command as `esmfold2`.

Kernel backends: `--backend fused` (default, bit-exact Triton), `fast` (those plus
approximate Triton kernels), or `none` (PyTorch). Optional `opt_core` sm_90
kernels are not installed.

## Python usage

```python
from esm.models.esmfold2 import ESMFold2InputBuilder, EsmFold2Model, ProteinInput, StructurePredictionInput

model = EsmFold2Model.from_pretrained("biohub/ESMFold2.1-Fast", device="cuda").eval()
model.set_kernel_backend("fused")
spi = StructurePredictionInput(sequences=[ProteinInput(id="A", sequence="MQIFVKTLTGKT...")])
result = ESMFold2InputBuilder().fold(model, spi, num_loops=3, num_sampling_steps=50, seed=0)
open("pred.cif", "w").write(result.complex.to_mmcif())
```

See the [upstream README](https://github.com/Biohub/esm/tree/v3.5.1#esmfold2) and
[tutorial](https://github.com/Biohub/esm/blob/v3.5.1/cookbook/tutorials/esmfold2.ipynb).

## Weights not baked in

`just build esmfold2.1/3.5.1_nv-cuda13_arm64_fast_weights --variant no-weights` skips the download.
Mount a Hugging Face hub cache at `/weights/huggingface` and `ccd.pkl` at
`/weights/esmfold2.1/ccd.pkl`. The image sets `HF_HUB_OFFLINE=1`.
EOF

WORKDIR /data

CMD ["esmfold2", "--help"]
