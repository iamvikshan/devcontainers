# syntax=docker/dockerfile:1@sha256:572cebbc2b15e6f84c077742952674889cb63cd5e9b80abdffcbe587b6f19183

FROM ghcr.io/iamvikshan/devcontainer/bun:latest@sha256:ef377fde2866257c168177e5880f99673abf747eef6da2d1008751426932bed1

# renovate: datasource=docker depName=oven/bun
ARG BUN_VERSION="1.5.0"

ARG USERNAME=root

# 4. Elevate to root, install Node/NPM, and drop privileges
USER root
RUN --mount=type=cache,target=/var/cache/apk \
    apk add --no-cache nodejs npm

USER ${USERNAME}

# 5. Inject Metadata for Skopeo Extraction
LABEL org.opencontainers.image.title="bunode" \
      org.opencontainers.image.base.name="ghcr.io/iamvikshan/devcontainer/bun:latest" \
      org.opencontainers.image.source="https://github.com/iamvikshan/devcontainers" \
      devcontainer.tool.bun="${BUN_VERSION}" \
      devcontainer.tool.node="latest"

CMD ["sleep", "infinity"]