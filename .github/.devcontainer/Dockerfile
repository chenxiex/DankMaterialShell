FROM archlinux:latest

ARG USERNAME=vscode
ARG USER_UID=1000
ARG USER_GID=1000

ENV LANG=C.UTF-8

RUN pacman -Sy --noconfirm archlinux-keyring \
    && pacman -Syu --noconfirm \
    && pacman -S --needed --noconfirm \
        accountsservice \
        base-devel \
        bash-completion \
        delve \
        dgop \
        fish \
        git \
        go \
        go-tools \
        gopls \
        kimageformats \
        kirigami \
        less \
        man-db \
        man-pages \
        openssh \
        qt6-declarative \
        qt6-imageformats \
        qt6-multimedia \
        quickshell \
        shellcheck \
        shfmt \
        sonnet \
        staticcheck \
        sudo \
        uv \
        zsh \
    && pacman -Scc --noconfirm \
    && groupadd --gid "${USER_GID}" "${USERNAME}" \
    && useradd --uid "${USER_UID}" --gid "${USER_GID}" -m -s /bin/bash "${USERNAME}" \
    && echo "${USERNAME} ALL=(ALL) NOPASSWD: ALL" > "/etc/sudoers.d/${USERNAME}" \
    && chmod 0440 "/etc/sudoers.d/${USERNAME}" \
    && install -d -m 1777 /tmp /var/tmp \
    && install -d -o "${USERNAME}" -g "${USERNAME}" "/home/${USERNAME}/go" \
    && install -d -o "${USERNAME}" -g "${USERNAME}" "/home/${USERNAME}/.cache" "/home/${USERNAME}/.cache/go-build"

USER ${USERNAME}
WORKDIR /workspaces/DankMaterialShell

ENV GOPATH=/home/${USERNAME}/go
ENV PATH=/home/${USERNAME}/go/bin:${PATH}
