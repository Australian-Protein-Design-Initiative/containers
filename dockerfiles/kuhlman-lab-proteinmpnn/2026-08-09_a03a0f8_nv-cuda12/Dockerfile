# Kuhlman Lab LigandMPNN fork (https://github.com/Kuhlman-Lab/ligandmpnn).
#
# Adds a YAML-config driven entrypoint (run_mpnn.py + configs/) and the EvoPro
# helper scripts on top of the upstream dauparas/LigandMPNN inference code.
#
# PyTorch comes from the cu124 wheel index; the wheels bundle their own CUDA
# runtime, so a plain python base image is enough (host needs a driver and the
# NVIDIA container runtime).
#
# Build like:
#   just build kuhlman-lab-proteinmpnn/2026-08-09_a03a0f8_nv-cuda12 --variant weights
#   just build kuhlman-lab-proteinmpnn/2026-08-09_a03a0f8_nv-cuda12 --variant no-weights

FROM python:3.11

LABEL org.opencontainers.image.source=https://github.com/Australian-Protein-Design-Initiative/containers
LABEL org.opencontainers.image.title="LigandMPNN (Kuhlman Lab fork)" \
      org.opencontainers.image.description="Kuhlman Lab LigandMPNN/ProteinMPNN inference with YAML configs; includes LigandMPNN, ProteinMPNN (vanilla/soluble/CA), HyperMPNN and PottsMPNN weights" \
      org.opencontainers.image.version="2026-08-09_a03a0f8" \
      org.opencontainers.image.revision="a03a0f8" \
      org.opencontainers.image.licenses="MIT" \
      org.opencontainers.image.vendor="Australian Protein Design Initiative" \
      org.opencontainers.image.base.name="docker.io/library/python:3.11"

ARG GIT_REPO=https://github.com/Kuhlman-Lab/ligandmpnn.git
ARG GIT_REF=a03a0f8
ARG PROTEINMPNN_REPO=https://github.com/dauparas/ProteinMPNN.git
ARG PROTEINMPNN_REF=8907e66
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
    pip install torch==2.5.1 --index-url https://download.pytorch.org/whl/cu124

# Upstream requirements.txt pins biopython==1.79 (no cp311 wheel) and
# ProDy==2.4.1 (which in turn caps biopython<=1.79); use ProDy 2.6.1, which
# drops that cap. numpy is held below 2.0 for the pinned torch/scipy stack.
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install \
        "numpy<2" \
        scipy==1.14.1 \
        ProDy==2.6.1 \
        biopython==1.84 \
        omegaconf==2.3.0 \
        ml-collections==0.1.1 \
        dm-tree==0.1.8

WORKDIR /app

# model_params/ is committed upstream (~120 MB); drop it in the same layer and
# fetch weights separately so DOWNLOAD_WEIGHTS=false really is weight-free.
RUN git clone ${GIT_REPO} /app/LigandMPNN && \
    cd /app/LigandMPNN && \
    git checkout ${GIT_REF} && \
    rm -rf .git model_params && \
    sed -i '1s;^;#!/usr/bin/env python\n;' run.py run_mpnn.py && \
    chmod +x run.py run_mpnn.py

ENV LIGANDMPNN_WEIGHTS=/weights/LigandMPNN \
    PATH="/app/LigandMPNN:${PATH}" \
    PYTHONPATH="/app/LigandMPNN"

# The bundled configs hardcode /proj/kuhl_lab/LigandMPNN/model_params - point
# them at the in-image weights directory.
RUN sed -i 's;/proj/kuhl_lab/LigandMPNN/model_params;/weights/LigandMPNN;g' \
        /app/LigandMPNN/configs/*.yaml && \
    mkdir -p /weights/LigandMPNN && \
    ln -s /weights/LigandMPNN /app/LigandMPNN/model_params && \
    ln -s /weights /models

# LigandMPNN / ProteinMPNN / SolubleMPNN / membrane MPNN / side-chain packer
# checkpoints, via the upstream download script.
RUN if [ "${DOWNLOAD_WEIGHTS}" = "true" ]; then \
        bash /app/LigandMPNN/get_model_params.sh /weights/LigandMPNN; \
    fi

# Original ProteinMPNN weights (vanilla / soluble / CA) from dauparas/ProteinMPNN.
RUN if [ "${DOWNLOAD_WEIGHTS}" = "true" ]; then \
        git clone ${PROTEINMPNN_REPO} /tmp/ProteinMPNN && \
        cd /tmp/ProteinMPNN && \
        git checkout ${PROTEINMPNN_REF} && \
        mkdir -p /weights/ProteinMPNN && \
        cp -r vanilla_model_weights soluble_model_weights ca_model_weights /weights/ProteinMPNN/ && \
        rm -rf /tmp/ProteinMPNN; \
    fi

# HyperMPNN and PottsMPNN retrained weights (vanilla ProteinMPNN checkpoint format).
RUN if [ "${DOWNLOAD_WEIGHTS}" = "true" ]; then \
        mkdir -p /weights/HyperMPNN && \
        cd /weights/HyperMPNN && \
        wget https://github.com/meilerlab/HyperMPNN/raw/refs/heads/main/retrained_models/v48_002_epoch240_hyper.pt && \
        wget https://github.com/meilerlab/HyperMPNN/raw/refs/heads/main/retrained_models/v48_010_epoch300_hyper.pt && \
        wget https://github.com/meilerlab/HyperMPNN/raw/refs/heads/main/retrained_models/v48_020_epoch300_hyper.pt && \
        wget https://github.com/meilerlab/HyperMPNN/raw/refs/heads/main/retrained_models/v48_030_epoch300_hyper.pt && \
        mkdir -p /weights/PottsMPNN && \
        cd /weights/PottsMPNN && \
        wget https://github.com/KeatingLab/PottsMPNN/raw/refs/heads/main/proteinmpnn_compatible_model_weights/pottsmpnn_20.pt && \
        wget https://github.com/KeatingLab/PottsMPNN/raw/refs/heads/main/proteinmpnn_compatible_model_weights/pottsmpnn_30.pt && \
        wget https://github.com/KeatingLab/PottsMPNN/raw/refs/heads/main/proteinmpnn_compatible_model_weights/pottsmpnn_msa_20.pt && \
        wget https://github.com/KeatingLab/PottsMPNN/raw/refs/heads/main/proteinmpnn_compatible_model_weights/sol_pottsmpnn_20.pt && \
        wget https://github.com/KeatingLab/PottsMPNN/raw/refs/heads/main/proteinmpnn_compatible_model_weights/sol_pottsmpnn_30.pt && \
        wget https://github.com/KeatingLab/PottsMPNN/raw/refs/heads/main/proteinmpnn_compatible_model_weights/sol_pottsmpnn_msa_20.pt; \
    fi

RUN cat > /README.md <<'EOF'
# kuhlman-lab-proteinmpnn (LigandMPNN, Kuhlman Lab fork)

Source: https://github.com/Kuhlman-Lab/ligandmpnn @ a03a0f8 (2026-08-09)

## Entrypoints

Both live in `/app/LigandMPNN` and are on `PATH`:

- `run.py` - upstream dauparas-style CLI (all options as flags).
- `run_mpnn.py` - Kuhlman Lab YAML-config entrypoint:
  `run_mpnn.py --config_file my.yaml [--pdb_path x.pdb] [--json_file specs.json]`

Example configs are in `/app/LigandMPNN/configs/` (`mpnn_basic.yaml`,
`mpnn_evopro.yaml`), with checkpoint paths rewritten to `/weights/LigandMPNN`.

Helper scripts for multi-PDB / residue-selection JSON input:
`generate_json.py`, `get_pdb_multi_json.py`, `get_sel_res_multi_json.py`.

## Weights

`/weights` (with `/models` as a backwards-compatible symlink):

- `/weights/LigandMPNN` - LigandMPNN, ProteinMPNN, SolubleMPNN, membrane MPNN
  and the side-chain packing checkpoint, in LigandMPNN format. Also reachable
  as `/app/LigandMPNN/model_params`. `$LIGANDMPNN_WEIGHTS` points here.
- `/weights/ProteinMPNN` - original dauparas/ProteinMPNN `vanilla_model_weights`,
  `soluble_model_weights`, `ca_model_weights`.
- `/weights/HyperMPNN` - meilerlab HyperMPNN retrained checkpoints.
- `/weights/PottsMPNN` - KeatingLab PottsMPNN ProteinMPNN-compatible checkpoints.

The ProteinMPNN/HyperMPNN/PottsMPNN checkpoints use the original ProteinMPNN
format, not the LigandMPNN format - they load with the original ProteinMPNN
code, not necessarily with `run.py --checkpoint_protein_mpnn`.

Images tagged `_no-weights` are built with `--build-arg DOWNLOAD_WEIGHTS=false`;
mount weights over `/weights` at run time.

## Example

    docker run --rm --gpus all -v $(pwd):/work -w /work \
      ghcr.io/australian-protein-design-initiative/containers/kuhlman-lab-proteinmpnn:2026-08-09_a03a0f8_nv-cuda12_weights \
      run.py --pdb_path input.pdb --out_folder /work/out --model_type ligand_mpnn
EOF

WORKDIR /app/LigandMPNN

CMD ["python", "/app/LigandMPNN/run.py", "--help"]
