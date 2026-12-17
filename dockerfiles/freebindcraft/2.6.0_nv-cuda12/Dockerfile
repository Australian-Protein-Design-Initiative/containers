# syntax=docker/dockerfile:1
###############################################################################
# FreeBindCraft v2.6.0 - amd64 / x86_64, CUDA 12
#
# Adapted from the upstream FreeBindCraft Dockerfile (cytokineking/FreeBindCraft),
# with the source cloned at a pinned tag at build time rather than COPYed, and the
# AlphaFold2 weights moved to /weights/freebindcraft so a no-weights variant can
# mount them at runtime.
#
# Since v2.4/v2.6 the Linux profile installs a pinned pip CUDA 12.9 stack (jax
# 0.11.2 + cuEquivariance) into a conda Python 3.12 env, plus an isolated
# PyTorch/tmol worker venv at ${CONDA_DIR}/envs/BindCraft/tmol-venv. CUDA user
# libraries come from pip wheels, so the runtime image only needs the CUDA base
# image and the host driver. The optional omm-cuda relax binary needs nvcc, so it
# is built in a separate devel stage.
#
# PyRosetta is off by default (OpenMM + sc-rs + FASPR + tmol instead). Build with
# --build-arg WITH_PYROSETTA=true to add it; note that redistributing such an
# image requires a PyRosetta agreement that permits it.
#
#   just build freebindcraft/2.6.0_nv-cuda12 --variant weights
#   just build freebindcraft/2.6.0_nv-cuda12 --variant no-weights
###############################################################################

ARG CUDA=12.9.1
ARG GIT_REPO=https://github.com/cytokineking/FreeBindCraft.git
ARG GIT_REF=v2.6.0

###############################################################################
# Stage 1: build the optional vendored CUDA Amber99SB relax binary (omm-relax)
# for sm_80-120 + PTX, so the runtime image needs no CUDA devel toolchain.
###############################################################################
FROM nvidia/cuda:${CUDA}-devel-ubuntu22.04 AS omm-builder

ARG GIT_REPO
ARG GIT_REF
ENV DEBIAN_FRONTEND=noninteractive
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update --quiet \
    && apt-get install --no-install-recommends --yes --quiet \
       ca-certificates \
       g++ \
       git

RUN git clone --quiet "${GIT_REPO}" /src \
    && git -C /src -c advice.detachedHead=false checkout "${GIT_REF}"

RUN bash /src/third_party/omm_relax/build_omm_relax.sh --archs=portable --force \
    && test -x /src/third_party/omm_relax/bin/omm-relax

###############################################################################
# Stage 2: runtime image
###############################################################################
FROM nvidia/cuda:${CUDA}-base-ubuntu22.04

LABEL org.opencontainers.image.source=https://github.com/Australian-Protein-Design-Initiative/containers
LABEL org.opencontainers.image.title="FreeBindCraft 2.6.0 (amd64, CUDA 12)"
LABEL org.opencontainers.image.description="FreeBindCraft v2.6.0 for x86_64 NVIDIA GPUs (pinned pip CUDA 12.9 profile, Python 3.12, tmol relax, PyRosetta optional)"
LABEL org.australian-protein-design-initiative.image.platforms="linux/amd64"
# Upstream licensing: FreeBindCraft is LicenseRef-AriaxBio-SAL-1.0 (see /app/LICENSE
# and /app/THIRD_PARTY_LICENSES.md in the image). AlphaFold2 parameters are CC-BY-4.0.
LABEL bio.ariax.freebindcraft.license="LicenseRef-AriaxBio-SAL-1.0" \
      bio.ariax.freebindcraft.license-file="/app/LICENSE" \
      bio.ariax.freebindcraft.third-party-notices="/app/THIRD_PARTY_LICENSES.md"

# FROM resets ARGs, so restate the ones this stage uses.
ARG GIT_REPO
ARG GIT_REF
ARG TARGETARCH

ENV DEBIAN_FRONTEND=noninteractive \
    TZ=Etc/UTC \
    CONDA_DIR=/opt/conda
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# The upstream Linux profile ships x86_64 native helper binaries (dssp, sc, FASPR)
# and pip wheels, and refuses to install elsewhere. Fail fast rather than mid-build.
RUN if [ "${TARGETARCH}" != "amd64" ]; then \
      echo "ERROR: freebindcraft/2.6.0_nv-cuda12 only supports linux/amd64 (got TARGETARCH='${TARGETARCH}')." >&2; \
      exit 1; \
    fi

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update --quiet \
    && apt-get install --no-install-recommends --yes --quiet \
       bash \
       build-essential \
       ca-certificates \
       curl \
       git \
       libgfortran5 \
       pkg-config \
       procps \
       rsync \
       tmux \
       unzip \
       wget

# Miniforge (conda-forge only - avoids the Anaconda defaults-channel ToS).
RUN wget -q -O /tmp/miniforge.sh \
       https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh \
    && bash /tmp/miniforge.sh -b -p "${CONDA_DIR}" \
    && rm -f /tmp/miniforge.sh

ENV PATH="${CONDA_DIR}/bin:${PATH}"

RUN conda config --set channel_priority strict \
    && conda config --set always_yes yes \
    && conda update -n base -c conda-forge conda \
    && conda clean -afy

# FreeBindCraft source at the pinned tag.
RUN git clone --quiet "${GIT_REPO}" /app \
    && git -C /app -c advice.detachedHead=false checkout "${GIT_REF}" \
    && git -C /app rev-parse HEAD > /app/.git-commit

WORKDIR /app

# Upstream drops DAlphaBall.gcc from PyRosetta-free images; match that.
ARG WITH_PYROSETTA=false
ARG WITH_TMOL=true
RUN if [ "${WITH_PYROSETTA}" != "true" ]; then rm -f /app/functions/DAlphaBall.gcc; fi

COPY --from=omm-builder /src/third_party/omm_relax/bin/ /app/third_party/omm_relax/bin/

RUN chmod +x /app/functions/dssp /app/functions/sc /app/functions/FASPR \
    && chmod +x /app/third_party/omm_relax/bin/omm-relax

# AlphaFold2 weights live under /weights/freebindcraft; /app/params is a symlink to
# it so the stock af_params_dir (the repo root) still resolves. /models -> /weights
# for backwards compatibility with older images.
RUN mkdir -p /weights/freebindcraft \
    && rm -rf /app/params \
    && ln -sfn /weights/freebindcraft /app/params \
    && ln -sfn /weights /models

# install_linux.sh always downloads the AF2 weights. Make that step skippable so the
# expensive install layer is shared by the weights and no-weights image variants.
RUN sed -i 's|^if \[\[ "$need_params" == true \]\]; then|if [[ "$need_params" == true \&\& "${BINDCRAFT_SKIP_PARAMS:-0}" != "1" ]]; then|' install_linux.sh \
    && grep -q 'BINDCRAFT_SKIP_PARAMS' install_linux.sh

# The install: conda env (Python 3.12) + pinned pip CUDA 12.9 profile + isolated
# tmol worker venv. --skip-gpu-check because no GPU is visible during the build.
RUN --mount=type=cache,target=/opt/conda/pkgs \
    --mount=type=cache,target=/root/.cache/pip \
    source "${CONDA_DIR}/etc/profile.d/conda.sh" \
    && EXTRA="" \
    && if [ "${WITH_PYROSETTA}" != "true" ]; then EXTRA="--no-pyrosetta"; fi \
    && if [ "${WITH_TMOL}" != "true" ]; then EXTRA="${EXTRA} --no-tmol"; fi \
    && BINDCRAFT_SKIP_PARAMS=1 \
       bash /app/install_bindcraft.sh --pkg_manager mamba --skip-gpu-check ${EXTRA} \
    && conda clean -afy

# Weights layer - cheap and separate, so both variants reuse the install above.
ARG DOWNLOAD_WEIGHTS=true
RUN if [ "${DOWNLOAD_WEIGHTS}" = "true" ]; then \
      echo "Baking AlphaFold2 weights into the image (~5.3 GB)..." && \
      curl -fL --retry 5 --retry-delay 5 --speed-limit 1024 --speed-time 300 \
        -o /tmp/alphafold_params_2022-12-06.tar \
        https://storage.googleapis.com/alphafold/alphafold_params_2022-12-06.tar && \
      tar -xf /tmp/alphafold_params_2022-12-06.tar --no-same-owner \
        -C /weights/freebindcraft && \
      rm -f /tmp/alphafold_params_2022-12-06.tar && \
      for model in 1 2 3 4 5; do \
        for variant in "" _ptm _multimer_v3; do \
          test -s "/weights/freebindcraft/params_model_${model}${variant}.npz" || \
            { echo "Missing params_model_${model}${variant}.npz" >&2; exit 1; }; \
        done; \
      done && \
      chmod a+r /weights/freebindcraft/*.npz; \
    else \
      echo "DOWNLOAD_WEIGHTS=${DOWNLOAD_WEIGHTS} - AlphaFold2 weights NOT baked in."; \
      echo "Mount them at /weights/freebindcraft (or /app/params) at runtime."; \
      chmod a+rwx /weights/freebindcraft; \
    fi \
    && chmod a+rX /weights

# Runtime environment. We do not `conda activate`, so replicate what the installed
# activate.d/freebindcraft-cuda.sh hook exports: CUDA user libraries come from the
# pip wheels, so LD_LIBRARY_PATH must stay empty rather than pointing at a toolkit.
ENV PATH="${CONDA_DIR}/envs/BindCraft/bin:${CONDA_DIR}/bin:${PATH}" \
    LD_LIBRARY_PATH="" \
    JAX_PLATFORMS=cuda \
    OPENMM_PLATFORM_ORDER=CUDA \
    OPENMM_DEFAULT_PLATFORM=CUDA \
    PYTHONUNBUFFERED=1 \
    BINDCRAFT_HOME=/app \
    TMOL_PYTHON=${CONDA_DIR}/envs/BindCraft/tmol-venv/bin/python \
    NVIDIA_VISIBLE_DEVICES=all \
    NVIDIA_DRIVER_CAPABILITIES=compute,utility

RUN cat > /usr/local/bin/bindcraft-entrypoint.sh <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

# BindCraft can open many files; raise the limit where the host allows it.
if command -v prlimit >/dev/null 2>&1; then
  prlimit --pid $$ --nofile=65536:65536 || true
else
  ulimit -n 65536 || true
fi

cd "${BINDCRAFT_HOME:-/app}"

exec "$@"
EOF
RUN chmod +x /usr/local/bin/bindcraft-entrypoint.sh

RUN cat > /README.md <<'EOF'
# FreeBindCraft 2.6.0 (amd64, CUDA 12)

Upstream: https://github.com/cytokineking/FreeBindCraft (tag v2.6.0)

- Code at `/app`, conda env `BindCraft` (Python 3.12) at `/opt/conda/envs/BindCraft`,
  already first on `PATH`.
- The isolated PyTorch/tmol relax worker is at
  `/opt/conda/envs/BindCraft/tmol-venv/bin/python` (`TMOL_PYTHON`).
- CUDA user libraries come from pinned pip wheels (CUDA 12.9), so `LD_LIBRARY_PATH`
  is deliberately empty. Only an NVIDIA driver supporting CUDA 12 is needed on the host.
- The optional `--relax-backend omm-cuda` binary is prebuilt at
  `/app/third_party/omm_relax/bin/omm-relax` (sm_80-120 + PTX).
- PyRosetta is NOT installed; the default scoring/relax path is tmol + OpenMM +
  sc-rs + FASPR. Pass `--no-pyrosetta` where a setting asks for it.

## Weights

AlphaFold2 parameters live in `/weights/freebindcraft` and `/app/params` is a
symlink to that directory (`/models` is a symlink to `/weights`). In the
`_no-weights` image, mount them there:

    docker run --rm --gpus all \
      -v /path/to/af2_params:/weights/freebindcraft \
      -v "$PWD/work:/work" \
      ghcr.io/australian-protein-design-initiative/containers/freebindcraft:2.6.0_nv-cuda12_no-weights \
      python bindcraft.py --settings /work/mytarget.json

## Run

    docker run --rm --gpus all -v "$PWD/work:/work" \
      ghcr.io/australian-protein-design-initiative/containers/freebindcraft:2.6.0_nv-cuda12_weights \
      python bindcraft.py --settings /work/mytarget.json

    apptainer exec --nv freebindcraft.sif python /app/bindcraft.py --settings mytarget.json

Check the install on a GPU host:

    python /app/extras/check_linux_installation.py --no-pyrosetta
EOF

ENTRYPOINT ["/usr/local/bin/bindcraft-entrypoint.sh"]
CMD ["python", "bindcraft.py", "--help"]
