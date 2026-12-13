# syntax=docker/dockerfile:1@sha256:572cebbc2b15e6f84c077742952674889cb63cd5e9b80abdffcbe587b6f19183

# This image is gh-runner plus the NVIDIA Container Toolkit, so it builds on the
# published gh-runner rather than repeating its Dockerfile, which drifted the
# moment one copy was edited without the other. Pinned by digest like any other
# base: Renovate opens the bump once a new gh-runner is released, and that bump
# is what releases this image with it.
ARG BASE_IMAGE=ghcr.io/this-is-tobi/tools/gh-runner:1.13.10@sha256:26e3a46b77c340b581cceb8dbfb61c768c10fe463db65bb5c2734b4075e540ca

FROM ${BASE_IMAGE} AS build

# Cache-busting marker, rewritten by refresh-images.yml. It has to be copied in
# for the refresh to mean anything: a context file no instruction reads never
# enters a layer's cache key, so every RUN below would be served from the build
# cache and the "refreshed" image would ship the exact same packages.
COPY .refresh /etc/.image-refresh

# A pipe otherwise reports only its last command, so a failed download feeding
# it would go unnoticed.
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# Installed as root rather than through sudo: the runner account exists to run
# workflows, and a build step gains nothing from going through it.
USER root

# Install NVIDIA Container Toolkit
# The signing key is the trust root for every package from this repository, so
# it is checked against the fingerprint NVIDIA publishes before apt uses it.
RUN install -d -m 0755 /etc/apt/keyrings \
  && curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey -o /tmp/nvidia-container-toolkit.asc \
  && GNUPG_TMP="$(mktemp -d)" \
  && gpg --homedir "${GNUPG_TMP}" --batch --show-keys --with-colons /tmp/nvidia-container-toolkit.asc \
    | grep -x 'fpr:::::::::C95B321B61E88C1809C4F759DDCAE044F796ECB0:' > /dev/null \
  && gpg --homedir "${GNUPG_TMP}" --batch --dearmor \
    -o /etc/apt/keyrings/nvidia-container-toolkit-keyring.gpg /tmp/nvidia-container-toolkit.asc \
  && rm -rf "${GNUPG_TMP}" /tmp/nvidia-container-toolkit.asc \
  && chmod a+r /etc/apt/keyrings/nvidia-container-toolkit-keyring.gpg \
  && curl -fsSL https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list \
    | sed 's#deb https://#deb [signed-by=/etc/apt/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' \
    > /etc/apt/sources.list.d/nvidia-container-toolkit.list \
  && apt-get update \
  && apt-get install -y nvidia-container-toolkit \
  && rm -rf /var/lib/apt/lists/*

# Back to the account gh-runner ends on, which is the user the image runs as.
USER runner
