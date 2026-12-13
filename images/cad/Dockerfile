# Pin the base image here. CI builds this image against the digest of exactly this
# version, so `docker build` and CI resolve the same layers. Changing BASE_VERSION is
# how you adopt a new base: a one-line, reviewable diff.
ARG BASE_NAME=ghcr.io/chrisbalmer/coder-images-base
ARG BASE_VERSION=2.3.0
# CI overrides BASE_REF with <name>@<digest>; locally it resolves to the pin above.
ARG BASE_REF=${BASE_NAME}:${BASE_VERSION}
# Digest CI actually resolved BASE_VERSION to; empty for a local build.
ARG BASE_DIGEST=
FROM ${BASE_REF}

USER root

# Mesa's software Vulkan driver (lavapipe). A workspace pod has no GPU, and without an adapter
# solidcraft-cli falls back to its CPU rasterizer, which leaves out surface-analysis colours,
# highlights and legends. With lavapipe it renders on the gpu-software tier, which draws them,
# in about a second per snapshot. No `apt upgrade`: this image inherits a patched base.
RUN apt update && \
    apt install --yes --no-install-recommends mesa-vulkan-drivers libvulkan1 && \
    apt clean && rm -rf /var/lib/apt/lists/*

# SolidCraft's headless CLI: command scripts, measurements, snapshots and the MCP server
# (`solidcraft-cli mcp --headless`). One self-contained binary per architecture, checked
# against checksums.sha256 (a file with no line there is refused first: `--ignore-missing`
# alone would pass it). Release assets name architectures as x86_64 and aarch64.
COPY images/cad/checksums.sha256 /tmp/checksums.sha256
ARG TARGETARCH
ARG SOLIDCRAFT_VERSION=0.63.0
RUN case "${TARGETARCH:-amd64}" in \
      amd64) ARCH=x86_64 ;; \
      arm64) ARCH=aarch64 ;; \
      *) echo "solidcraft: unsupported TARGETARCH '${TARGETARCH}'" >&2; exit 1 ;; \
    esac && \
    mkdir /tmp/solidcraft && cd /tmp/solidcraft && \
    f="solidcraft-cli-${SOLIDCRAFT_VERSION}-linux-${ARCH}.tar.gz" && \
    curl -fsSLO "https://github.com/tangency-labs/solidcraft/releases/download/v${SOLIDCRAFT_VERSION}/${f}" && \
    { grep -q "  ${f}\$" /tmp/checksums.sha256 || { echo "no checksum for ${f}" >&2; exit 1; }; } && \
    sha256sum --ignore-missing --check /tmp/checksums.sha256 && \
    tar xzf "${f}" && \
    install -d /opt/solidcraft && \
    install -m 0755 "solidcraft-cli-${SOLIDCRAFT_VERSION}-linux-${ARCH}/solidcraft-cli" /opt/solidcraft/ && \
    install -m 0644 "solidcraft-cli-${SOLIDCRAFT_VERSION}-linux-${ARCH}/LICENSE-APACHE" \
      "solidcraft-cli-${SOLIDCRAFT_VERSION}-linux-${ARCH}/LICENSE-MIT" \
      "solidcraft-cli-${SOLIDCRAFT_VERSION}-linux-${ARCH}/NOTICE" /opt/solidcraft/ && \
    ln -s /opt/solidcraft/solidcraft-cli /usr/local/bin/solidcraft-cli && \
    cd / && rm -rf /tmp/solidcraft /tmp/checksums.sha256

# The Python client (`import solidcraft as sc`), for scripts with loops or computed positions,
# and room for whatever an agent installs to trace a design. The venv lives outside
# /home/coder: a workspace mounts its persistent home volume there, and a Kubernetes volume is
# not seeded from the image, so anything installed under it disappears. It is owned by coder,
# so `pip install` into it works without sudo.
COPY src/cad/requirements.txt /tmp/requirements.txt
RUN install -d -o coder -g coder /opt/venvs/cad

USER coder

RUN python3 -m venv /opt/venvs/cad && \
    /opt/venvs/cad/bin/pip install --no-cache-dir --upgrade pip && \
    /opt/venvs/cad/bin/pip install --no-cache-dir -r /tmp/requirements.txt

ENV VIRTUAL_ENV=/opt/venvs/cad
ENV PATH="/opt/venvs/cad/bin:$PATH"
# The client uses this CLI and never downloads its own copy into the home directory.
ENV SOLIDCRAFT_CLI=/usr/local/bin/solidcraft-cli
ENV SOLIDCRAFT_NO_DOWNLOAD=1

# Smoke test, as the workspace user (uid 1000, no sudo), on each architecture built: the CLI
# runs, finds lavapipe, models and measures a plate with a corner cut, and renders it. HOME is a
# scratch folder so nothing the CLI writes lands in the image's /home/coder.
RUN test "$(id -u):$(id -g)" = 1000:1000 && \
    export HOME=/tmp/smoke && mkdir -p /tmp/smoke && cd /tmp/smoke && \
    solidcraft-cli --version && \
    solidcraft-cli gpu | python3 -c 'import json, sys; d = json.load(sys.stdin); print(d["renderer"]); sys.exit(d["renderer"] != "gpu-software")' && \
    printf '%s' '[{"command":"solid.box","params":{"name":"Plate","length":40,"width":30,"height":10}},{"command":"solid.cylinder","params":{"name":"Hole","radius":5,"height":10,"operation":"cut"}}]' > plate.json && \
    solidcraft-cli eval plate.json --json-out eval.json && \
    python3 -c 'import json; v = json.load(open("eval.json"))["bodies"][0]["volume_mm3"]; print(v); assert abs(v - 11803.6505) < 0.01' && \
    solidcraft-cli snapshot plate.json --out plate.png --width 320 --height 240 && test -s plate.png && \
    python3 -c 'import solidcraft' && \
    cd / && rm -rf /tmp/smoke

# Provenance, last on purpose: an ARG is part of the cache key of every later RUN, and
# these change on every commit, so declared any earlier they rebuild the whole image.
# CI overwrites them; the defaults keep a local build honest. VERSION is namespaced with
# `ci/` so an untagged build can never masquerade as a release.
# The base ARGs are declared before FROM, so this stage must re-declare them to use them.
ARG BASE_NAME
ARG BASE_VERSION
ARG BASE_DIGEST
ARG VERSION=ci/dev
ARG GIT_SHA=unknown
ARG BUILD_CREATED=1970-01-01T00:00:00Z
ARG IMAGE_DESCRIPTION=3D CAD: SolidCraft's headless CLI and MCP server, its Python client, and software Vulkan for rendering
LABEL org.opencontainers.image.title="coder-images-cad" \
      org.opencontainers.image.description="${IMAGE_DESCRIPTION}" \
      org.opencontainers.image.base.name="${BASE_NAME}:${BASE_VERSION}" \
      org.opencontainers.image.base.digest="${BASE_DIGEST}" \
      org.opencontainers.image.source="https://github.com/chrisbalmer/coder-images" \
      org.opencontainers.image.revision="${GIT_SHA}" \
      org.opencontainers.image.version="${VERSION}" \
      org.opencontainers.image.created="${BUILD_CREATED}"
