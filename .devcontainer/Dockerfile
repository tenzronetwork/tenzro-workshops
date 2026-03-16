FROM mcr.microsoft.com/devcontainers/java:3-25-trixie

ARG CANTON_VER=3.4.11

USER vscode

RUN curl https://get.digitalasset.com/install/install.sh | sh \
&& ln -s /home/vscode/.dpm/bin/dpm /home/vscode/.dpm/bin/daml

ENV PATH="${PATH}:/home/vscode/.dpm/bin:/home/vscode/canton/bin"

RUN dpm install ${CANTON_VER}

RUN curl -fSL --retry 5 --retry-delay 10 --retry-all-errors --connect-timeout 30 \
        "https://github.com/digital-asset/canton/releases/download/v${CANTON_VER}/canton-open-source-${CANTON_VER}.tar.gz" \
        -o /tmp/canton.tar.gz \
    && mkdir -p /home/vscode/canton \
    && tar xzf /tmp/canton.tar.gz -C /home/vscode/canton --strip-components=1 \
    && rm /tmp/canton.tar.gz
