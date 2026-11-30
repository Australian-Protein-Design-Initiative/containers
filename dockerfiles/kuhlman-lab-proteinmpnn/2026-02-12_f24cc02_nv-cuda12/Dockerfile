# Kuhlman Lab ProteinMPNN fork (https://github.com/Kuhlman-Lab/proteinmpnn).
#
# Adds flag-file input parsing, multi-state / bidirectional design, MCMC
# sampling and EvoPro integration on top of dauparas/ProteinMPNN.
#
# Upstream ships a conda environment (setup/proteinmpnn_cu12.4.yml) exported
# from the Anaconda `defaults` channel with full build strings, pinned to
# python 3.10 and mostly jupyter/plotting packages the inference code never
# imports. The actual runtime dependencies are numpy, pandas, matplotlib,
# biopython and torch, so this image installs those with pip on a plain python
# base instead. PyTorch comes from the cu124 wheel index (same torch 2.4.0 the
# upstream README recommends for H100s); the wheels bundle their own CUDA
# runtime, so the host only needs a driver and the NVIDIA container runtime.
#
# Build like:
#   just build kuhlman-lab-proteinmpnn/2026-02-12_f24cc02_nv-cuda12 --variant weights
#   just build kuhlman-lab-proteinmpnn/2026-02-12_f24cc02_nv-cuda12 --variant no-weights

FROM python:3.11

LABEL org.opencontainers.image.source=https://github.com/Australian-Protein-Design-Initiative/containers
LABEL org.opencontainers.image.title="ProteinMPNN (Kuhlman Lab fork)" \
      org.opencontainers.image.description="Kuhlman Lab ProteinMPNN fork: flag-file input parsing, multi-state and bidirectional design, MCMC sampling, EvoPro integration; includes the ProteinMPNN vanilla/soluble/CA weights and HyperMPNN weights" \
      org.opencontainers.image.version="2026-02-12_f24cc02" \
      org.opencontainers.image.revision="f24cc02" \
      org.opencontainers.image.licenses="MIT" \
      org.opencontainers.image.vendor="Australian Protein Design Initiative" \
      org.opencontainers.image.base.name="docker.io/library/python:3.11"

ARG GIT_REPO=https://github.com/Kuhlman-Lab/proteinmpnn.git
ARG GIT_REF=f24cc02
ARG DOWNLOAD_WEIGHTS=true

ENV DEBIAN_FRONTEND=noninteractive \
    PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update && apt-get install -y --no-install-recommends \
    git \
    wget \
    && rm -rf /var/lib/apt/lists/*

# PyTorch first so the cu124 index is not used to resolve the other packages.
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install torch==2.4.0 torchvision==0.19.0 \
        --index-url https://download.pytorch.org/whl/cu124

# numpy is held below 2.0 for torch 2.4 and the pre-numpy-2 fork code.
# ml-collections and absl-py are not imported by the inference scripts but are
# needed by the EvoPro integration that calls into this package.
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install \
        "numpy<2" \
        pandas==2.2.3 \
        matplotlib==3.9.2 \
        biopython==1.84 \
        ml-collections==0.1.1 \
        absl-py==2.1.0

WORKDIR /app

# `from turtle import pos` in make_tied_positions_dict.py is an unused stray
# import that drags in tkinter; drop it.
RUN git clone ${GIT_REPO} /app/proteinmpnn && \
    cd /app/proteinmpnn && \
    git checkout ${GIT_REF} && \
    rm -rf .git && \
    sed -i '/^from turtle import pos$/d' run/helper_scripts/make_tied_positions_dict.py && \
    sed -i '1s;^;#!/usr/bin/env python\n;' \
        run/generate_json.py run/run_protein_mpnn.py run/run_mpnn.py && \
    chmod +x run/generate_json.py run/run_protein_mpnn.py run/run_mpnn.py

# The code resolves weights as <run/>/model_weights with no override hook, so
# move the bundled checkpoints to /weights/ProteinMPNN and symlink them back.
RUN mkdir -p /weights && \
    mv /app/proteinmpnn/run/model_weights /weights/ProteinMPNN && \
    ln -s /weights/ProteinMPNN /app/proteinmpnn/run/model_weights && \
    ln -s /weights /models

ENV PROTEINMPNN_WEIGHTS=/weights/ProteinMPNN \
    PATH="/app/proteinmpnn/run:${PATH}" \
    PYTHONPATH="/app/proteinmpnn/run"

# The ProteinMPNN checkpoints ship in the repo, so the no-weights variant drops
# them. bidir_table.pt is a small lookup table, not a model, and is kept.
RUN if [ "${DOWNLOAD_WEIGHTS}" != "true" ]; then \
        find /weights/ProteinMPNN -name '*.pt' ! -name 'bidir_table.pt' -delete; \
    fi

# HyperMPNN retrained weights (same checkpoint format as vanilla ProteinMPNN).
RUN if [ "${DOWNLOAD_WEIGHTS}" = "true" ]; then \
        mkdir -p /weights/HyperMPNN && \
        cd /weights/HyperMPNN && \
        wget https://github.com/meilerlab/HyperMPNN/raw/refs/heads/main/retrained_models/v48_002_epoch240_hyper.pt && \
        wget https://github.com/meilerlab/HyperMPNN/raw/refs/heads/main/retrained_models/v48_010_epoch300_hyper.pt && \
        wget https://github.com/meilerlab/HyperMPNN/raw/refs/heads/main/retrained_models/v48_020_epoch300_hyper.pt && \
        wget https://github.com/meilerlab/HyperMPNN/raw/refs/heads/main/retrained_models/v48_030_epoch300_hyper.pt; \
    fi

RUN cat > /README.md <<'EOF'
# kuhlman-lab-proteinmpnn

Source: https://github.com/Kuhlman-Lab/proteinmpnn @ f24cc02 (2026-02-12)

The Kuhlman Lab fork of ProteinMPNN: flag-file input parsing, multi-state and
bidirectional design, MCMC sampling, and EvoPro integration.

## Entrypoints

All in `/app/proteinmpnn/run`, which is on `PATH` and `PYTHONPATH`:

- `generate_json.py @json.flags` - parse design constraints into
  `proteinmpnn_res_specs.json`.
- `run_protein_mpnn.py @proteinmpnn.flags` - run the design.
- `run_mpnn.py` - the EvoPro-facing variant of the same run script.

Usual two-step invocation:

    generate_json.py @json.flags
    run_protein_mpnn.py @proteinmpnn.flags

Worked examples are in `/app/proteinmpnn/examples` (monomer, complex,
multi-state, MCMC) with `json.flags` / `proteinmpnn.flags` pairs to copy.

## Weights

`/weights` (with `/models` as a backwards-compatible symlink):

- `/weights/ProteinMPNN` - the checkpoints shipped in the fork: `v_48_*`
  (vanilla), `s_48_*` (soluble), `ca_48_*` (CA-only), plus `bidir_table.pt`
  used by `--bidirectional`. Also reachable as
  `/app/proteinmpnn/run/model_weights`, which is where the code looks.
  `$PROTEINMPNN_WEIGHTS` points here.
- `/weights/HyperMPNN` - meilerlab HyperMPNN retrained checkpoints. The fork
  only accepts the model names in `MODEL_NAMES` (`run/mpnn_utils.py`), so to
  use one, copy it into `/weights/ProteinMPNN` under an accepted name.

Images tagged `_no-weights` are built with `--build-arg DOWNLOAD_WEIGHTS=false`;
mount weights over `/weights` at run time. A mount over `/weights` also hides
`bidir_table.pt`, so include it in the mounted `ProteinMPNN/` directory if you
use `--bidirectional`.

## Example

    docker run --rm --gpus all -v $(pwd):/work -w /work \
      ghcr.io/australian-protein-design-initiative/containers/kuhlman-lab-proteinmpnn:2026-02-12_f24cc02_nv-cuda12_weights \
      bash -c "generate_json.py @json.flags && run_protein_mpnn.py @proteinmpnn.flags"
EOF

WORKDIR /app/proteinmpnn

CMD ["generate_json.py", "--help"]
