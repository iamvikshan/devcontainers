# syntax=docker/dockerfile:1@sha256:572cebbc2b15e6f84c077742952674889cb63cd5e9b80abdffcbe587b6f19183

# renovate: datasource=docker depName=ubuntu
ARG UBUNTU_VERSION="26.04@sha256:a8417def3fc37c2d8cf513fe69ef871d415a45a27847779fae461c5047710edd"

FROM ubuntu:${UBUNTU_VERSION}

# Re-declare ARGs after FROM
ARG UBUNTU_VERSION
ARG USERNAME=root
ENV DEBIAN_FRONTEND=noninteractive

# 1. Consolidated User Creation & Permissions
RUN if [ "${USERNAME}" != "root" ]; then \
        echo "${USERNAME}" | grep -Eq '^[a-z_][a-z0-9_-]*[$]?$' || { echo "Invalid USERNAME: ${USERNAME}" >&2; exit 1; }; \
        if ! id -u ${USERNAME} > /dev/null 2>&1; then \
            useradd -m -s /bin/zsh ${USERNAME}; \
        fi \
        && usermod -aG sudo ${USERNAME}; \
    fi

# 2. OS Packages & Mise Tooling (BuildKit Cached)
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates zsh git sudo curl unzip xz-utils jq btop tree openssh-client ripgrep \
    && curl -fsSL https://mise.run | MISE_INSTALL_PATH=/usr/local/bin/mise sh \
    && if [ "${USERNAME}" != "root" ]; then \
        mkdir -p /etc/sudoers.d \
        && echo "${USERNAME} ALL=(ALL) NOPASSWD:ALL" > "/etc/sudoers.d/${USERNAME}" \
        && chmod 0440 "/etc/sudoers.d/${USERNAME}" \
        && visudo -cf "/etc/sudoers.d/${USERNAME}"; \
    fi \
    && rm -rf /var/lib/apt/lists/*

# 3. Remote ZSH Configuration & Tmux Injection
RUN HOME_DIR=$(if [ "${USERNAME}" = "root" ]; then echo "/root"; else echo "/home/${USERNAME}"; fi) \
    && mkdir -p "${HOME_DIR}" \
    && git clone --depth=1 https://github.com/ohmyzsh/ohmyzsh.git "${HOME_DIR}/.oh-my-zsh" \
    && git clone --depth=1 https://github.com/zsh-users/zsh-autosuggestions "${HOME_DIR}/.oh-my-zsh/custom/plugins/zsh-autosuggestions" \
    && git clone --depth=1 https://github.com/zsh-users/zsh-syntax-highlighting "${HOME_DIR}/.oh-my-zsh/custom/plugins/zsh-syntax-highlighting" \
    && curl -fsSL https://raw.githubusercontent.com/iamvikshan/.github/refs/heads/main/scripts/universal.zshrc -o "${HOME_DIR}/.zshrc" \
    && echo 'eval "$(mise activate zsh)"' >> "${HOME_DIR}/.zshrc" \
    && if [ "${USERNAME}" != "root" ]; then chown -R "${USERNAME}:${USERNAME}" "${HOME_DIR}"; fi

# 4. Global PATH Injection for Downstream Mise Layers
# Prepending the shims directories prevents downstream Docker builds from needing manual symlinks for mise-installed tools
ENV PATH="/root/.local/share/mise/shims:/home/${USERNAME}/.local/share/mise/shims:$PATH"

USER ${USERNAME}

# 5. Inject Metadata for Skopeo Extraction
LABEL org.opencontainers.image.title="ubuntu" \
      org.opencontainers.image.source="https://github.com/iamvikshan/devcontainers" \
      org.opencontainers.image.base.name="ubuntu:${UBUNTU_VERSION}" \
      devcontainer.tool.ubuntu="${UBUNTU_VERSION}" \
      devcontainer.tool.mise="latest"

CMD ["sleep", "infinity"]