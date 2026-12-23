# stablyai/orca publishes its headless server (a Remote Orca Server run with
# `orca-ide serve`) only as a release tarball that carries its own Node
# runtime, and no container image. This unpacks that tarball onto a Node base,
# which the agent CLIs the server drives need, together with the tools those
# agents expect to find in a shell.
#
# The tarball is checked against the sha256sums published in the same
# release, as upstream's install docs do.
# https://github.com/stablyai/orca/blob/main/docs/site/content/docs/remote-servers.mdx

# renovate: datasource=github-releases depName=stablyai/orca
ARG ORCA_VERSION=1.4.319
# renovate: datasource=npm depName=@anthropic-ai/claude-code
ARG CLAUDE_CODE_VERSION=2.1.357
# renovate: datasource=npm depName=@openai/codex
ARG CODEX_VERSION=0.179.0

FROM node:26-trixie-slim
ARG ORCA_VERSION
ARG CLAUDE_CODE_VERSION
ARG CODEX_VERSION
ARG TARGETARCH

# tini reaps the processes agents leave behind: the server is not an init.
RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      ca-certificates curl git git-lfs jq less openssh-client procps \
      python3 ripgrep tini unzip \
 && rm -rf /var/lib/apt/lists/*

RUN set -eu; \
    case "$TARGETARCH" in \
      amd64) arch=x64 ;; \
      arm64) arch=arm64 ;; \
      *) echo "unsupported arch: $TARGETARCH" >&2; exit 1 ;; \
    esac; \
    base="https://github.com/stablyai/orca/releases/download/v${ORCA_VERSION}"; \
    tarball="orca-server-linux-${arch}.tar.gz"; \
    cd /tmp; \
    curl -fsSLO "$base/$tarball" -O "$base/orca-server-sha256sums.txt"; \
    # grep, not --ignore-missing: a sums file without our tarball must fail.
    grep " ${tarball}\$" orca-server-sha256sums.txt | sha256sum --check -; \
    mkdir -p /opt/orca-server; \
    tar -xzf "$tarball" -C /opt/orca-server --strip-components=1; \
    rm -f "$tarball" orca-server-sha256sums.txt; \
    # On Linux the CLI is orca-ide (GNOME's screen reader owns `orca`). No
    # screen reader here, so `orca` works too, as in upstream's docs.
    ln -s /opt/orca-server/bin/orca-ide /usr/local/bin/orca-ide; \
    ln -s /opt/orca-server/bin/orca-ide /usr/local/bin/orca; \
    orca-ide --version

RUN npm install -g --no-audit --no-fund \
      "@anthropic-ai/claude-code@${CLAUDE_CODE_VERSION}" \
      "@openai/codex@${CODEX_VERSION}" \
 && npm cache clean --force \
 && claude --version \
 && codex --version

# The CLIs are root-owned and pinned here: their self-updaters would only fail.
ENV DISABLE_AUTOUPDATER=1

# The image's `node` user (uid/gid 1000). Its home is meant to be a volume:
# Orca's profile, the agents' logins, repositories and worktrees all live there.
USER node
WORKDIR /home/node

EXPOSE 6768
ENTRYPOINT ["/usr/bin/tini", "--", "orca-ide"]
# No pairing offer in the log: pair a device with `orca-ide pair` from a shell
# in the container.
CMD ["serve", "--port", "6768", "--no-pairing"]
