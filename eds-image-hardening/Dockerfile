ARG BASE_IMAGE="quay.io/jupyter/base-notebook:x86_64-ubuntu-24.04"

FROM ${BASE_IMAGE}

# Declaring build arguments
ARG GIT_PROJECT
ARG GIT_BRANCH
ARG GIT_COMMIT_AUTHOR
ARG GIT_COMMIT_SHA
ARG NOTEBOOK_IMAGE
ARG NOTEBOOK_MAINTAINER

# Defining labels
LABEL maintainer="I&D/SAT/AAM"
LABEL git-project=${GIT_PROJECT}
LABEL git-branch=${GIT_BRANCH}
LABEL git-commit-author=${GIT_COMMIT_AUTHOR}
LABEL git-commit-sha=${GIT_COMMIT_SHA}

# Fix: https://github.com/hadolint/hadolint/wiki/DL4006
# Fix: https://github.com/koalaman/shellcheck/wiki/SC3014
SHELL ["/bin/bash", "-o", "pipefail", "-c"]


# Switching to root user for global packages installations
USER root

# Persisting Image informations in env
ENV NOTEBOOK_IMAGE=${NOTEBOOK_IMAGE} \
    NOTEBOOK_MAINTAINER=${NOTEBOOK_MAINTAINER} \
    NOTEBOOK_GIT_PROJECT=${GIT_PROJECT} \
    NOTEBOOK_GIT_BRANCH=${GIT_BRANCH} \
    NOTEBOOK_GIT_COMMIT_SHA=${GIT_COMMIT_SHA}

# Installing extra requirements
RUN apt-get update --yes && \
    apt-get upgrade --yes && \
    apt-get install --yes --no-install-recommends \
        bash-completion \
        binutils \
        curl \
        dos2unix \
        fonts-firacode \
        gcc \
        g++ \
        git \
        libgl1 \
        libglx-mesa0 \
        make \
        openssh-client \
        tree \
        vim \
        &&\
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# Switching to NB_USER for local tools/libs installation
USER ${NB_USER}

# Copying config files for base environment update & custom conda configuration
COPY --chown=${NB_USER}:${NB_GID} "./eds-image-hardening/config/conda-base-env-update.yaml" "${CONDA_DIR}/conda-base-env-update.yaml"
COPY --chown=${NB_USER}:${NB_GID} "./eds-image-hardening/config/.condarc" "${CONDA_DIR}/.condarc"

# Installing environment dependencies according to the YAML env file copied earlier
RUN mamba env update \
        --name base \
        --file "${CONDA_DIR}/conda-base-env-update.yaml" && \
    mamba clean --all -f -y

RUN jupyter labextension update --all

# Disabling unwanted extensions & locking the extension manager
RUN jupyter labextension disable \
        @jupyterlab/extensionmanager-extension \
        @jupyterlab/docmanager-extension:download \
        @jupyterlab/filebrowser-extension:download \
        @jupyter/collaboration-extension:shared-link && \
    jupyter labextension lock

# Switching to root user to set all permissions after packages installations
USER root

# Add nodejs tools
# COPY  "./eds-image-hardening/config/npm-packages.txt" "/tmp/npm-packages.txt"
<<<<<<< HEAD
# COPY  "./eds-image-hardening/config/npm-packages.txt" "/tmp/npm-packages.txt"
=======
>>>>>>> origin/main

# RUN xargs npm cache clean --force && \
#     xargs npm install -g npm@latest &&\
#     xargs npm install -g < /tmp/npm-packages.txt &&\
#     xargs npm install -g npm-check-updates &&\
#     xargs npm cache clean --force
<<<<<<< HEAD
# RUN xargs npm cache clean --force && \
#     xargs npm install -g npm@latest &&\
#     xargs npm install -g < /tmp/npm-packages.txt &&\
#     xargs npm install -g npm-check-updates &&\
#     xargs npm cache clean --force

#  # Clean up
# RUN rm  /tmp/npm-packages.txt

WORKDIR /opt/jupyter-language-servers

COPY "./eds-image-hardening/config/npm-packages.json" "./package.json"

RUN npm install -g npm@latest && \
    npm install --omit=dev && \
    npm cache clean --force

# Expose language server executables
ENV PATH="/opt/jupyter-language-servers/node_modules/.bin:${PATH}"

WORKDIR "${HOME}"
=======

#  # Clean up
# RUN rm  /tmp/npm-packages.txt

WORKDIR /opt/jupyter-language-servers

COPY "./eds-image-hardening/config/npm-packages.json" "./package.json"

RUN npm install -g npm@latest && \
    npm install --omit=dev && \
    npm cache clean --force

# Expose language server executables
ENV PATH="/opt/jupyter-language-servers/node_modules/.bin:${PATH}"

>>>>>>> origin/main

# Setting permissions and freezing base env
RUN fix-permissions "/home/${NB_USER}" && \
    chown -R root:root "${CONDA_DIR}" && \
    chmod -R 755 "${CONDA_DIR}"

# Switching to NB_USER that will be the runtime notebook user
USER ${NB_USER}

# Setting correct user name for the environment
ENV USER=${NB_USER}
# Enabling the hidden symlink file to be used by the ContentManager, for Jupyter LSP
# Ref. step 6. of Jupyter LSP installation doc -> https://github.com/krassowski/jupyterlab-lsp/blob/main/README.md#installation
ENV NOTEBOOK_ARGS="--ContentsManager.allow_hidden=True"
# Disabling local python user site (no pip install outside of dedicated conda envs)
ENV PYTHONNOUSERSITE=1
# Setting MAMBA_ROOT_PREFIX to avoir warnings
ENV MAMBA_ROOT_PREFIX="${CONDA_DIR}"

# Copying jupyter config templates
COPY --chown=${NB_USER}:${NB_GID} ./eds-image-hardening/config/templates/ /opt/jupyter/templates
# Copying eds-notebook init script
COPY --chown=${NB_USER}:${NB_GID} ./eds-image-hardening/scripts/init-eds-notebook.sh /usr/local/bin/before-notebook.d/init-eds-notebook.sh

# for default config
ENV JUPYTER_CONFIG_PATH="/opt/jupyter/etc/"

# Copying jupyter default user setting
COPY --chown=${NB_USER}:${NB_GID} ./eds-image-hardening/config/lab/ /opt/jupyter/etc/lab
