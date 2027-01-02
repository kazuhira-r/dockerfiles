FROM ubuntu:26.04

ENV LANG=ja_JP.UTF-8
ENV TZ=Asia/Tokyo

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
                    curl \
                    vim \
                    unzip \
                    sudo \
                    adduser \
                    lsb-release \
                    ca-certificates \
                    build-essential \
                    language-pack-en \
                    language-pack-ja \
                    tzdata \
                    python3-pip \
                    python3-venv \
                    pipx \
                    openjdk-25-jdk \
                    maven \
                    shellcheck \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

RUN deluser -remove-home ubuntu

RUN addgroup --gid 1000 user \
    && adduser --uid 1000 --gid 1000 --disabled-login --gecos '' user \
    && usermod -G sudo user

RUN echo "Defaults:user !requiretty" >> /etc/sudoers.d/user \
    && echo "user ALL=(ALL)      NOPASSWD: ALL" >> /etc/sudoers.d/user \
    && chmod 440 /etc/sudoers.d/user

RUN update-locale LANG=ja_JP.UTF-8 LANGUAGE=ja_JP:

RUN curl -fsSL https://deb.nodesource.com/setup_26.x | bash; \
    apt-get update \
    && apt-get install -y nodejs --no-install-recommends \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

USER user
WORKDIR /home/user

RUN curl -fsSL https://chatgpt.com/codex/install.sh | bash

RUN curl -LsSf https://astral.sh/uv/install.sh | sh
RUN curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y

RUN pipx install apm-cli

ENV PATH=/home/user/.local/bin:$PATH

CMD ["codex"]
