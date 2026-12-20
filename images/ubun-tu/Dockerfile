# syntax=docker/dockerfile:1@sha256:572cebbc2b15e6f84c077742952674889cb63cd5e9b80abdffcbe587b6f19183

# renovate: datasource=docker depName=oven/bun
ARG BUN_VERSION="1.5.0"

# 1. Define Bun Source for Multi-Stage Copy (using glibc-compatible slim image)
FROM oven/bun:${BUN_VERSION}-slim AS bun_source

# 2. Base Image Tracking
FROM ghcr.io/iamvikshan/devcontainer/ubuntu:latest@sha256:6d66c41c604c0b7b7f7b6d0b15438c97c81f381e62b2c82d411cebd938c51459

# 3. Re-declare ARGs for Renovate tracking and Label injection
ARG BUN_VERSION
ARG USERNAME=root

# 4. Elevate to root to copy binaries and install global tools
USER root

COPY --from=bun_source /usr/local/bin/bun /usr/local/bin/bun
RUN ln -s /usr/local/bin/bun /usr/local/bin/bunx

# Install r2git natively via Bun and symlink it globally for non-root execution
RUN bun install -g @syncron/r2git \
    && ln -sf /root/.bun/bin/* /usr/local/bin/ \
    && rm -rf /root/.bun/install/cache /tmp/*

# 5. Drop privileges
USER ${USERNAME}

# 6. Inject Metadata for Skopeo Extraction
LABEL org.opencontainers.image.title="ubun-tu" \
      org.opencontainers.image.source="https://github.com/iamvikshan/devcontainers" \
      org.opencontainers.image.base.name="ghcr.io/iamvikshan/devcontainer/ubuntu:latest" \
      devcontainer.tool.bun="${BUN_VERSION}" \
      devcontainer.tool.mise="latest" \
      devcontainer.tool.r2git="latest"

CMD ["sleep", "infinity"]