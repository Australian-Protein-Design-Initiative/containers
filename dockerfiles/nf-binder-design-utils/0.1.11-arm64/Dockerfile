# syntax=docker/dockerfile:1.4
# Build like:
#   just build nf-binder-design-utils/0.1.11-arm64 --pull
#
# The nf-binder-design utility image for arm64 / aarch64 (eg DGX Spark GB10). The amd64 sibling is
# nf-binder-design-utils/0.1.11.
#
# Contents are identical to the amd64 image: 0.1.11 already selects its downloads with
# `dpkg --print-architecture`, and quarto, csvtk and pdbtk all publish linux arm64 builds, so no
# source changes were needed. This directory exists because `just build` takes the platform from
# the image's own platforms label, so a second architecture needs a second tag.
#
# Several nf-binder-design processes run here - PREPARE_RFD4_INPUT, RFD4_FILTER_DESIGNS,
# COMBINE_RFD4_SCORES, the FoldSeek and reporting steps - and on an arm64 host the amd64 image
# fails them with `exec format error`.
#
# Over 0.1.8-arm64 this adds the two tools 0.1.9 to 0.1.11 introduced, both pure Python and so
# architecture-independent: PXMeter (pxm, the folding spec REFOLD_SPEC and FOLD_SPEC write) and
# ipSAE2 (the ipsae2 score column). Without an arm64 build of these, an arm64 run has to pin
# FOLD_PARSE_CONFIDENCE and FOLD_SCORE_AF2 back to 0.1.8-arm64 and loses the ipsae2 column,
# and REFOLD_SPEC cannot run at all.

ARG QUARTO_VERSION=1.8.25
ARG MDANALYSIS_VERSION=2.10.0
# biotite must stay below 2.0: peppr calls biotite.structure.AffineTransformation,
# which 2.0 renamed to RigidTransformation.
ARG BIOTITE_VERSION=1.5.0
ARG PEPPR_VERSION=0.13.1
ARG ARPEGGIA_VERSION=0.10.2
# PXMeter, from the APDI fork, pinned to a commit rather than a branch: the fork
# moves independently of upstream and a pipeline run must not change behaviour
# because someone pushed to main.
ARG PXMETER_REF=71c98de65b44913a853ac094a66bbecb93e7e79c
# ipSAE2, from the APDI fork, pinned for the same reason. The fork carries one
# change: upstream refuses a nonpolymer chain holding several residues, which is
# exactly what an N-glycan is (NAG-NAG-BMA), so scoring a glycosylated complex
# raised instead of returning a number.
ARG IPSAE2_REF=6076c7cf8409a5df8613e7cc113eb39d9618a74a
ARG BASE_IMAGE=python:3.13-slim

FROM ${BASE_IMAGE}

ARG QUARTO_VERSION
ARG MDANALYSIS_VERSION
ARG BIOTITE_VERSION
ARG PEPPR_VERSION
ARG ARPEGGIA_VERSION
ARG PXMETER_REF
ARG IPSAE2_REF

LABEL org.opencontainers.image.source=https://github.com/Australian-Protein-Design-Initiative/containers
LABEL org.opencontainers.image.url="https://github.com/Australian-Protein-Design-Initiative/nf-binder-design"
LABEL org.opencontainers.image.title="nf-binder-design-utils (arm64)"
LABEL org.opencontainers.image.description="Miscellaneous Python, structure and reporting tools used by the nf-binder-design workflow, built for arm64 / aarch64, with JupyterLab and Marimo for interactive analysis"
LABEL org.opencontainers.image.version="0.1.11"
LABEL org.opencontainers.image.base.name="docker.io/library/python:3.13-slim"
LABEL org.opencontainers.image.base.digest="sha256:fdc02ec63f6f10b14a31159fbccb15b7b85a990ec27d7bf120e725a70fb256d7"
LABEL org.opencontainers.image.usage="docker run --rm -v \$(pwd):/data -w /data nf-binder-design-utils:0.1.11-arm64 python my_script.py"
LABEL org.australian-protein-design-initiative.image.platforms="linux/arm64"

# This image has various miscellaneous packages and tools used for parts of the
# nf-binder-design workflow (https://github.com/Australian-Protein-Design-Initiative/nf-binder-design)
# (eg, end-of-pipeline reporting, general Python scripts)
# We also add Jupyterlab and Marimo to allow for development of interactive analysis in the
# same environment.

# Set environment variables
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    DEBIAN_FRONTEND=noninteractive

# Install system dependencies and Node.js 20.x
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    git \
    libopenmpi-dev \
    curl \
    gnupg \
    ca-certificates \
    procps \
    pandoc \
    gemmi \
    openbabel \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

RUN ARCH=$(dpkg --print-architecture) && \
    curl -L -o quarto-${QUARTO_VERSION}-linux-${ARCH}.deb https://github.com/quarto-dev/quarto-cli/releases/download/v${QUARTO_VERSION}/quarto-${QUARTO_VERSION}-linux-${ARCH}.deb && \
    dpkg -i quarto-${QUARTO_VERSION}-linux-${ARCH}.deb && \
    rm quarto-${QUARTO_VERSION}-linux-${ARCH}.deb

# Install Node.js 20.x
RUN curl -fsSL https://deb.nodesource.com/setup_20.x | bash - && \
    apt-get install -y nodejs && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# Verify Node.js installation
RUN node --version && npm --version

# Install csvtk
RUN ARCH=$(dpkg --print-architecture) && \
    curl -L https://github.com/shenwei356/csvtk/releases/download/v0.35.0/csvtk_linux_${ARCH}.tar.gz | \
    tar -xvz -C /usr/bin/ csvtk && \
    chmod +x /usr/bin/csvtk

# Install pdbtk
RUN ARCH=$(dpkg --print-architecture) && \
    curl -L https://github.com/pansapiens/pdbtk/releases/download/v0.1.1/pdbtk-linux-${ARCH} >/usr/bin/pdbtk \
    && chmod +x /usr/bin/pdbtk

# Upgrade pip and install Python packages globally
RUN pip install --upgrade pip && \
    pip install --no-cache-dir \
    MDAnalysis[analysis]==${MDANALYSIS_VERSION} \
    biotite==${BIOTITE_VERSION} \
    gemmi \
    pandas \
    biopython \
    altair \
    seaborn\
    matplotlib \
    scipy \
    scikit-learn \
    plotly \
    statsmodels \
    itables

# peppr: DockQ, fnat/iRMSD/LRMSD, interface lDDT and clash counts over biotite
# AtomArrays, used by bin/rmsd4all.py --dockq. arpeggia: interatomic interaction
# types (hydrogen bonds, hydrophobic, pi-stacking, ...) in a complex. Both publish
# aarch64 wheels, so neither needs a source build here.
RUN pip install --no-cache-dir \
    peppr==${PEPPR_VERSION} \
    arpeggia==${ARPEGGIA_VERSION}

RUN pip install --no-cache-dir \
    jupyterlab \
    ipywidgets \
    jupyter_core \
    matplotlib-inline

RUN pip install --no-cache-dir \
    "marimo[recommended]"

# Install Jupyter widget extension
RUN jupyter labextension install @jupyter-widgets/jupyterlab-manager

# Confirm the arch-dependent tools are actually runnable, rather than finding out in a pipeline run
RUN quarto --version \
    && csvtk version \
    && pdbtk --help > /dev/null \
    && python -c "import MDAnalysis, biotite, gemmi, pandas, Bio, numpy, scipy, sklearn, matplotlib, seaborn, altair, plotly, statsmodels, itables; print('python stack ok')" \
    && python -c "import peppr, arpeggia, polars; print('peppr', peppr.__version__); assert callable(peppr.dockq)" \
    && python -c "import biotite.structure as struc; assert hasattr(struc, 'AffineTransformation'), 'biotite is too new for peppr'"

RUN cat > /README.md <<'EOF'
# nf-binder-design-utils (arm64)

Utility image for the
[nf-binder-design](https://github.com/Australian-Protein-Design-Initiative/nf-binder-design)
workflow, built for arm64 / aarch64. The amd64 sibling tag is `0.1.11`.

The contents match the amd64 image. This tag exists only so that arm64 hosts (eg DGX Spark GB10)
can run the workflow's post-processing steps, which otherwise fail with `exec format error`.

## Contents

- Python 3.13 with pandas, numpy, scipy, scikit-learn, statsmodels, biopython, MDAnalysis,
  biotite and gemmi
- Plotting and reporting: matplotlib, seaborn, altair, plotly, itables, pandoc, Quarto
- Structure and table command line tools: `pdbtk`, `csvtk`, `gemmi`, `openbabel`
- Complex scoring: peppr (DockQ, fnat/iRMSD/LRMSD, interface lDDT, clash counts), arpeggia
  (interatomic interaction types) and ipSAE2 (`ipsae`, virtual-group interface scoring)
- Folding input conversion: PXMeter (`pxm gen-input`), mmCIF or AF3 JSON to AF3 / Protenix /
  Boltz / OpenFold3 input
- JupyterLab and Marimo, for interactive analysis in the same environment

## Use

```bash
docker run --rm -v "$(pwd)":/data -w /data \
  ghcr.io/australian-protein-design-initiative/containers/nf-binder-design-utils:0.1.11-arm64 \
  python my_script.py
```

JupyterLab is the default command, on port 8888:

```bash
docker run --rm -p 8888:8888 -v "$(pwd)":/data -w /data \
  ghcr.io/australian-protein-design-initiative/containers/nf-binder-design-utils:0.1.11-arm64
```

To use it from nf-binder-design on an arm64 host, override the container for the processes that
use this image, for example in a config file:

```groovy
process {
    withName: '.*' {
        container = { task.container?.contains('nf-binder-design-utils')
            ? 'ghcr.io/australian-protein-design-initiative/containers/nf-binder-design-utils:0.1.11-arm64'
            : task.container }
    }
}
```
EOF

# PXMeter (Australian-Protein-Design-Initiative fork): converts an mmCIF or an AF3
# JSON into any of AF3 / Protenix / Boltz / OpenFold3 input, keeping multi-CCD
# ligands and covalent bonds where the target format can express them. The fork adds
# visible warnings (upstream logs drops at debug level, so a silently dropped glycan
# looked like a clean run), an --on-unsupported policy, a drop report, pxm
# check-input, bond topology inherited from a reference structure, and an
# _entity_poly cross-check against atom_site for writers that emit a corrupt one.
#
# biotite is repeated here so the resolver cannot satisfy PXMeter's own
# "biotite>=1.2.0" by upgrading past 2.0 and breaking peppr.
#
# Installed last so changing the pin does not invalidate the layers above it.
# PXMeter pins gemmi==0.7.0, which publishes no linux aarch64 wheel (0.7.3 is the first
# that does), so it has to be built from source here where the amd64 image takes a wheel.
#
# gemmi 0.7.0 declares `nanobind >=2.2` as a build requirement but its CMakeLists calls
# find_package(nanobind 2.2.0), and nanobind's CMake config treats a different major as
# incompatible - so an isolated build env, which resolves nanobind 3.x, fails to configure.
# PIP_CONSTRAINT does not reach that env, so the build deps are installed up front and
# gemmi is built with --no-build-isolation against them.
#
# Pinning nanobind rather than moving gemmi off 0.7.0 keeps this image's contents identical
# to the amd64 0.1.11 sibling, which is the point of having a separate tag.
RUN pip install --no-cache-dir \
    "scikit-build-core~=0.10.7" \
    "nanobind>=2.2,<3" \
    cmake \
    ninja \
    && pip install --no-cache-dir --no-build-isolation gemmi==0.7.0 \
    && python -c "import gemmi; assert gemmi.__version__ == '0.7.0', gemmi.__version__; print('gemmi', gemmi.__version__, 'built from source')"

RUN pip install --no-cache-dir \
    "pxmeter @ git+https://github.com/Australian-Protein-Design-Initiative/PXMeter.git@${PXMETER_REF}" \
    biotite==${BIOTITE_VERSION}

# Check pxm runs and that installing it did not drag biotite past peppr's ceiling
RUN pxm --help >/dev/null \
    && pxm gen-input --help >/dev/null \
    && python -c "import gemmi; assert gemmi.__version__ == '0.7.0', gemmi.__version__" \
    && python -c "import biotite; assert biotite.__version__ == '${BIOTITE_VERSION}', biotite.__version__" \
    && python -c "import biotite.structure as struc; assert hasattr(struc, 'AffineTransformation'), 'pxmeter pulled biotite past peppr'" \
    && python -c "import peppr; assert callable(peppr.dockq)"

# ipSAE2 (Australian-Protein-Design-Initiative fork): interface scoring that collapses
# a multi-chain target and binder into virtual groups (--group), which is what makes
# ipSAE meaningful for an assembly rather than a chain pair. Not on PyPI, so it comes
# from git. Installed with --no-deps: its own pins would pull numpy/pandas/biotite
# versions past what peppr and MDAnalysis above were resolved against, and everything
# it imports is already here.
RUN pip install --no-cache-dir --no-deps \
    "ipsae2 @ git+https://github.com/Australian-Protein-Design-Initiative/IPSAE2.git@${IPSAE2_REF}"

# Check ipsae2 imports, exposes its CLI, and still carries the fork's one change -
# a glycan is a nonpolymer chain of several residues, and upstream raises on it.
RUN python -c "import ipsae; print('ipsae2', ipsae.__version__)" \
    && ipsae --help >/dev/null \
    && python -c "from ipsae import cli; from ipsae.readers import read_atoms" \
    && python -c "import inspect, ipsae.readers as r; src = inspect.getsource(r.classify); assert 'multiple nonpolymer residues' not in src, 'ipsae2 fork patch missing: upstream still refuses multi-residue nonpolymer chains'"

# Create a non-root user to run the application
RUN useradd -m nfbd-user
WORKDIR /home/nfbd-user/app

# Set proper ownership for the working directory
RUN chown -R nfbd-user:nfbd-user /home/nfbd-user/app

# Switch to non-root user for running the application
USER nfbd-user

# Set default port for Jupyter
EXPOSE 8888

# Set the entrypoint to jupyter
CMD ["jupyter", "lab", "--ip=0.0.0.0", "--no-browser"]
