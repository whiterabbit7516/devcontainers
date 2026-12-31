################################################################################
# parameters
################################################################################

ARG IMAGE_VARIANT="ubuntu26.04"

################################################################################
# base image
################################################################################

FROM --platform=linux/amd64 mcr.microsoft.com/devcontainers/base:${IMAGE_VARIANT}

################################################################################
# cache invalidation
################################################################################

ARG INVALIDATE_CACHE="counter-55"
ENV INVALIDATE_CACHE=${INVALIDATE_CACHE}

################################################################################
# context
################################################################################

WORKDIR /devcontainer/build/
USER root

################################################################################
# repository setup
################################################################################

# apt tools
RUN apt-get update -q \
  && apt-get install -y -q wget apt-transport-https software-properties-common

# microsoft
WORKDIR /devcontainer/build/microsoft/
RUN wget -q https://packages.microsoft.com/config/ubuntu/$(lsb_release -rs)/packages-microsoft-prod.deb \
  && dpkg -i packages-microsoft-prod.deb 
# temporary until base:ubuntu-24.10 is available
RUN add-apt-repository -y ppa:dotnet/backports

# hashicorp
WORKDIR /devcontainer/build/hashicorp/
RUN wget -O - https://apt.releases.hashicorp.com/gpg | gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg \
  && echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | tee /etc/apt/sources.list.d/hashicorp.list

# kubernetes
WORKDIR /devcontainer/build/kubernetes/
RUN apt-get install -y -q apt-transport-https ca-certificates curl \
    && curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.35/deb/Release.key | gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg \
    && chmod 644 /etc/apt/keyrings/kubernetes-apt-keyring.gpg \
    && echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.35/deb/ /" | tee /etc/apt/sources.list.d/kubernetes.list

# gcloud
WORKDIR /devcontainer/build/gcloud/
RUN curl -fsSL https://packages.cloud.google.com/apt/doc/apt-key.gpg -o google-cloud.key \
  && gpg --dearmor -o /usr/share/keyrings/cloud.google.gpg ./google-cloud.key \
  && echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] https://packages.cloud.google.com/apt cloud-sdk main" > /etc/apt/sources.list.d/google-cloud-sdk.list

# teleport
WORKDIR /devcontainer/build/teleport/
RUN curl https://apt.releases.teleport.dev/gpg -o /usr/share/keyrings/teleport-archive-keyring.asc \
    && . /etc/os-release \
    && echo "deb [signed-by=/usr/share/keyrings/teleport-archive-keyring.asc] https://apt.releases.teleport.dev/${ID?} ${VERSION_CODENAME?} stable/v18" | tee /etc/apt/sources.list.d/teleport.list > /dev/null

# 1password
WORKDIR /devcontainer/build/1password/
RUN curl -sS https://downloads.1password.com/linux/keys/1password.asc | gpg --dearmor --output /usr/share/keyrings/1password-archive-keyring.gpg \
  && echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/1password-archive-keyring.gpg] https://downloads.1password.com/linux/debian/$(dpkg --print-architecture) stable main" | tee /etc/apt/sources.list.d/1password.list \
  && mkdir -p /etc/debsig/policies/AC2D62742012EA22/ \
  && curl -sS https://downloads.1password.com/linux/debian/debsig/1password.pol | tee /etc/debsig/policies/AC2D62742012EA22/1password.pol \
  && mkdir -p /usr/share/debsig/keyrings/AC2D62742012EA22 \
  && curl -sS https://downloads.1password.com/linux/keys/1password.asc | gpg --dearmor --output /usr/share/debsig/keyrings/AC2D62742012EA22/debsig.gpg

# RUN add-apt-repository universe
COPY etc.apt.preferences /etc/apt/preferences
RUN apt-get update -q

################################################################################
# powershell
################################################################################

WORKDIR /devcontainer/build/powershell/
RUN curl -L -o /tmp/powershell.tar.gz https://github.com/PowerShell/PowerShell/releases/download/v7.7.1/powershell-7.7.1-linux-x64.tar.gz \
    && mkdir -p /opt/microsoft/powershell/7 \
    && tar zxf /tmp/powershell.tar.gz -C /opt/microsoft/powershell/7 \
    && rm -f /tmp/powershell.tar.gz \
    && chmod +x /opt/microsoft/powershell/7/pwsh \
    && ln -s /opt/microsoft/powershell/7/pwsh /usr/bin/pwsh \
    && pwsh --version;

RUN pwsh -noni -nol -nop -c Install-Module PSReadLine,PSFzf,ZLocation,Powershell-Yaml,pwsh-dotenv -Scope AllUsers -Force;

SHELL ["/usr/bin/pwsh", "-nop", "-nol", "-c"]

################################################################################
# core utilities
################################################################################

RUN apt-get install -y -q vim ranger file pciutils direnv ripgrep jq jsonnet \
    && rg --version \
    && jq --version \
    && jsonnet --version;

# yq 
WORKDIR /devcontainer/build/yq/
RUN iwr https://github.com/mikefarah/yq/releases/latest/download/yq_linux_amd64.tar.gz -outfile yq.tar.gz \
  && tar xzf yq.tar.gz \
  && Remove-Item yq.tar.gz \
  && chmod +x ./yq_linux_amd64 \
  && mv ./yq_linux_amd64 /usr/local/bin/yq \
  && /usr/local/bin/yq --version;

# fzf (apt packaged version is out of date)
WORKDIR /devcontainer/build/fzf/
RUN iwr https://github.com/junegunn/fzf/releases/download/v0.74.0/fzf-0.74.0-linux_amd64.tar.gz -outfile fzf.tar.gz \
  && tar xzf fzf.tar.gz \
  && Remove-Item fzf.tar.gz \
  && chmod +x fzf \
  && mv fzf /usr/local/bin/fzf \
  && fzf --version;

# pkl
WORKDIR /devcontainer/build/pkl/
RUN iwr https://github.com/apple/pkl/releases/latest/download/pkl-linux-amd64 -outfile pkl \
  && chmod +x pkl \
  && mv pkl /usr/local/bin/pkl \
  && pkl --version

# btop
WORKDIR /devcontainer/build/btop/
RUN iwr https://github.com/aristocratos/btop/releases/latest/download/btop-x86_64-unknown-linux-musl.tar.gz -outfile btop.tar.gz \
  && tar xzf ./btop.tar.gz \
  && Remove-Item btop.tar.gz \
  && chmod +x ./btop/bin/btop \
  && mv ./btop/bin/btop /usr/local/bin/btop

################################################################################
# network utilities
################################################################################

RUN apt-get install -y -q iputils-ping dnsutils socat ipcalc dnsmasq wireguard \
    tcpdump mtr-tiny traceroute iproute2 nmap netcat-openbsd iperf3 ethtool \
    conntrack nftables iputils-arping iputils-tracepath openssl \
    charon-systemd strongswan-swanctl
RUN echo "wireshark-common wireshark-common/install-setuid boolean true" | debconf-set-selections
RUN apt-get install -y -q wireshark tshark termshark

################################################################################
# rust
################################################################################

WORKDIR /devcontainer/build/rust/
RUN curl https://sh.rustup.rs -sSf | sh -s -- -y
RUN /root/.cargo/bin/cargo version \
  && ln -s /root/.cargo/bin/cargo /usr/local/bin/cargo \
  && cargo version
RUN apt-get install -y pkg-config

################################################################################
# dotnet
################################################################################

RUN apt-get install -y -q dotnet-sdk-10.0 \
  && dotnet --list-sdks \
  && dotnet --version

################################################################################
# java
################################################################################

# RUN apt-get install -y -q openjdk-8-jdk \
#   && javac -version

################################################################################
# npm / typescript
################################################################################

RUN apt-get install -y -q npm \
    && npm version

RUN npm cache clean -f \
    && npm install -g n \
    && n stable

# typescript
RUN npm install --global typescript ts-node \
    && tsc --version \
    && ts-node --version

# package managers
RUN npm install --global pnpm yarn yo \
  && pnpm --version \
  && yarn --version \
  && yo --version

# ecosystem tools
RUN npm install --global @nestjs/cli prettier turbo oclif \
  && nest --version \
  && prettier --version \
  && turbo --version \
  && oclif --version;

################################################################################
# go
################################################################################

WORKDIR /devcontainer/build/go/
RUN iwr https://go.dev/dl/go1.21.6.linux-amd64.tar.gz -outfile go.tar.gz \
  && tar -C /usr/local -xzf ./go.tar.gz \
  && Remove-Item go.tar.gz \
  && /usr/local/go/bin/go version

################################################################################
# python
################################################################################

RUN apt-get install -y -q python3 python3-pip pipenv \
    && python3 --version \
    && pip3 --version \
    && pipenv --version

# ################################################################################
# # kcl
# ################################################################################

# WORKDIR /devcontainer/build/kcl/
# RUN iwr https://github.com/kcl-lang/cli/releases/latest/download/kcl-v0.12.8-linux-amd64.tar.gz -outfile kcl.tar.gz \
#   && tar xzf kcl.tar.gz \
#   && chmod +x ./kcl \
#   && mv ./kcl /usr/local/bin/kcl \
#   && kcl --version

################################################################################
# vscode
################################################################################

RUN npm install -g @devcontainers/cli \
  && devcontainer --version

RUN npm install -g generator-code \
    && yo --generators

################################################################################
# tmux
################################################################################

WORKDIR /devcontainer/build/tmux/

RUN iwr https://github.com/tmux/tmux-builds/releases/download/v3.7c/tmux-3.7c-linux-x86_64.tar.gz -outfile tmux.tar.gz \
  && tar xzf ./tmux.tar.gz \
  && Remove-Item tmux.tar.gz \
  && chown root:root ./tmux \
  && chmod +x ./tmux \
  && mv ./tmux /usr/local/bin/tmux \
  && tmux -V;

# too stale
# RUN apt-get install -y -q tmux \
#     && tmux -V;

# tmux plugin manager
RUN git clone --depth 1 https://github.com/tmux-plugins/tpm /root/.tmux/plugins/tpm;

################################################################################
# cmux
################################################################################

WORKDIR /devcontainer/build/cmux/
RUN curl -fsSL https://cmux.com/tui/install.sh | sh \
  && chmod +x /root/.cmux/bin/cmux \
  && mv /root/.cmux/bin/cmux /usr/local/bin/cmux \
  && cmux --version;

################################################################################
# 1password
################################################################################

RUN apt install -y 1password-cli \
    && op --version;

################################################################################
# github
################################################################################

WORKDIR /devcontainer/build/github/
RUN iwr https://github.com/cli/cli/releases/download/v2.89.0/gh_2.89.0_linux_amd64.tar.gz -outfile gh.tar.gz \
    && tar xzf gh.tar.gz gh_2.89.0_linux_amd64/bin/gh \
    && Remove-Item gh.tar.gz \
    && mv gh_2.89.0_linux_amd64/bin/gh /usr/local/bin/gh \
    && gh --version;

################################################################################
# gitlab
################################################################################

WORKDIR /devcontainer/build/gitlab/
RUN iwr https://gitlab.com/gitlab-org/cli/-/releases/v1.114.0/downloads/glab_1.114.0_linux_amd64.tar.gz -outfile glab.tar.gz \
    && tar xzf glab.tar.gz bin/glab \
    && Remove-Item glab.tar.gz \
    && mv bin/glab /usr/local/bin/glab \
    && glab --version;

################################################################################
# copilot
################################################################################

WORKDIR /devcontainer/build/copilot/
RUN npm install -g @github/copilot \
    && copilot --version;

################################################################################
# claude
################################################################################

WORKDIR /devcontainer/build/claude/
RUN curl -fsSL https://claude.ai/install.sh | bash \
    && /root/.local/bin/claude --version;

################################################################################
# codex
################################################################################

RUN npm install -g @openai/codex \
    && codex --version;

################################################################################
# antigravity
################################################################################

WORKDIR /devcontainer/build/antigravity/
RUN curl -fsSL https://antigravity.google/cli -o install.sh \
    && bash install.sh --dir /usr/local/bin \
    && rm install.sh \
    && agy --version;

################################################################################
# opencode
################################################################################

RUN npm install -g opencode-ai \
  && opencode --version;

################################################################################
# linear
################################################################################

WORKDIR /devcontainer/build/linear/
RUN iwr https://github.com/schpet/linear-cli/releases/latest/download/linear-x86_64-unknown-linux-gnu.tar.xz -outfile linear.tar.xz \
  && tar -xJf ./linear.tar.xz \
  && cd ./linear-x86_64-unknown-linux-gnu \
  && chmod +x ./linear \
  && mv ./linear /usr/local/bin/linear \
  && linear --version

################################################################################
# hashicorp
################################################################################

# terraform
RUN apt-get install -y -q terraform \
    && terraform version;

# terragrunt
WORKDIR /devcontainer/build/terragrunt/
RUN iwr https://github.com/gruntwork-io/terragrunt/releases/latest/download/terragrunt_linux_amd64.tar.gz -outfile terragrunt.tar.gz \
    && tar xzf terragrunt.tar.gz \
    && Remove-Item terragrunt.tar.gz \
    && chmod +x ./terragrunt_linux_amd64 \
    && mv ./terragrunt_linux_amd64 /usr/local/bin/terragrunt \
    && terragrunt --version;

# vault
RUN apt-get install -y -q vault \
    && apt-get install --reinstall -y -q vault \
    && vault version;

# nomad
RUN apt-get install -y -q nomad \
    && nomad version;

# damon
WORKDIR /devcontainer/build/damon/
RUN curl -fsSLo damon.tar.gz https://codeload.github.com/hashicorp/damon/tar.gz/d092148b815d4c3dd70fac90dda8c86163a2140d \
    && '7964bfc41dba8d0b07b29d78c6e3c9384e29ed0596571d7176f1f1551610c1e4  damon.tar.gz' | sha256sum --check \
    && /usr/bin/mkdir -p src \
    && tar -xzf damon.tar.gz -C src --strip-components=1 \
    && /usr/local/go/bin/go -C src build -mod=readonly -o /usr/local/bin/damon ./cmd/damon \
    && Remove-Item -Recurse -Force src, damon.tar.gz \
    && damon --version;

# wander
WORKDIR /devcontainer/build/wander/
RUN curl -fsSLo wander.tar.gz https://github.com/robinovitch61/wander/releases/download/v1.1.2/wander_1.1.2_Linux_x86_64.tar.gz \
    && 'e96e450d30272f4f6f47997046c6e418281976f4e96459fbb0cd5c6082390413  wander.tar.gz' | sha256sum --check \
    && tar -xzf wander.tar.gz wander \
    && install -m 0755 ./wander /usr/local/bin/wander \
    && Remove-Item -Force ./wander, wander.tar.gz \
    && wander --version;

# consul
RUN apt-get install -y -q consul \
    && consul version;

################################################################################
# docker
################################################################################

RUN apt-get install -y -q docker.io docker-compose docker-buildx podman \
    && docker --version \
    && docker compose version \
    && docker buildx version \
    && podman --version;

################################################################################
# aws
################################################################################

WORKDIR /devcontainer/build/aws/
RUN iwr "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -outfile "awscliv2.zip" \
    && unzip -q awscliv2.zip \
    && ./aws/install \
    && rm -rf aws* \
    && aws --version

################################################################################
# gcloud
################################################################################

RUN apt-get install -y -q google-cloud-cli \
  && gcloud --version;

################################################################################
# lattitude
################################################################################

# erroring: cli.latitude.sh/install.sh returns 403 ("under maintenance for external IPs"); re-enable once restored
# WORKDIR /devcontainer/build/lattitude/
# RUN curl -fsSL https://cli.latitude.sh/install.sh | sh \
#   && lsh --version;

################################################################################
# kubernetes
################################################################################

RUN apt-get install -y -q kubectl kubeadm kubelet \
    && kubectl version --client \
    && kubeadm version \
    && kubelet --version

# kustomize
WORKDIR /devcontainer/build/kustomize/
RUN iwr https://github.com/kubernetes-sigs/kustomize/releases/download/kustomize%2Fv5.8.3/kustomize_v5.8.3_linux_amd64.tar.gz -outfile kustomize.tar.gz \
    && tar xzf ./kustomize.tar.gz kustomize \
    && Remove-Item kustomize.tar.gz \
    && chmod +x ./kustomize \
    && mv ./kustomize /usr/local/bin/kustomize \
    && kustomize version;

# k9s
WORKDIR /devcontainer/build/k9s/
RUN iwr https://github.com/derailed/k9s/releases/latest/download/k9s_Linux_amd64.tar.gz -outfile k9s.tar.gz \
    && tar xzf k9s.tar.gz k9s \
    && Remove-Item k9s.tar.gz \
    && mv k9s /usr/local/bin/k9s \
    && k9s version

# kubectx
WORKDIR /devcontainer/build/kubectx/
RUN iwr https://github.com/ahmetb/kubectx/releases/download/v0.9.5/kubectx_v0.9.5_linux_x86_64.tar.gz -outfile kubectx.tar.gz \
    && tar xzf kubectx.tar.gz kubectx \
    && Remove-Item kubectx.tar.gz \
    && mv kubectx /usr/local/bin/kubectx \
    && kubectx --help

# kubens
WORKDIR /devcontainer/build/kubens/
RUN iwr https://github.com/ahmetb/kubectx/releases/download/v0.9.5/kubens_v0.9.5_linux_x86_64.tar.gz -outfile kubens.tar.gz \
    && tar xzf kubens.tar.gz kubens \
    && Remove-Item kubens.tar.gz \
    && mv kubens /usr/local/bin/kubens \
    && kubens --help

# kubeseal
WORKDIR /devcontainer/build/kubeseal/
RUN iwr https://github.com/bitnami-labs/sealed-secrets/releases/download/v0.28.0/kubeseal-0.28.0-linux-amd64.tar.gz -outfile kubeseal.tar.gz \
    && tar xzf kubeseal.tar.gz kubeseal \
    && Remove-Item kubeseal.tar.gz \
    && chmod +x ./kubeseal \
    && mv kubeseal /usr/local/bin/kubeseal \
    && kubeseal --version

# helm
WORKDIR /devcontainer/build/helm/
RUN iwr https://get.helm.sh/helm-v3.17.0-linux-amd64.tar.gz -outfile helm.tar.gz \
    && tar xzf helm.tar.gz linux-amd64/helm \
    && Remove-Item helm.tar.gz \
    && mv linux-amd64/helm /usr/local/bin/helm \
    && helm version

# argo cd
WORKDIR /devcontainer/build/argo-cd/
RUN iwr https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64 -outfile argocd \
    && chmod +x ./argocd \
    && mv ./argocd /usr/local/bin/argocd \
    && argocd version --client

 # kargo
WORKDIR /devcontainer/build/kargo/
RUN $kargo_version = (Invoke-RestMethod https://akuity.github.io/kargo/1.12/version.txt).Trim(); \
  iwr "https://github.com/akuity/kargo/releases/download/$kargo_version/kargo-linux-amd64" -outfile kargo \
  && chmod +x ./kargo \
  && mv ./kargo /usr/local/bin/kargo \
  && kargo version;

# vcluster
WORKDIR /devcontainer/build/vcluster/
RUN iwr https://github.com/loft-sh/vcluster/releases/latest/download/vcluster-linux-amd64 -outfile vcluster \
    && chmod +x ./vcluster \
    && mv ./vcluster /usr/local/bin/vcluster \
    && vcluster --version

################################################################################
# teleport
################################################################################

WORKDIR /devcontainer/build/teleport/
RUN apt-get install -y -q teleport \
    && teleport version \
    && tsh version \
    && tctl version

# # distro package is out of date
#  RUN iwr https://cdn.teleport.dev/teleport-v18.11.10-linux-amd64-bin.tar.gz -outfile teleport.tar.gz \
#   && tar xzf teleport.tar.gz \
#   && mv ./teleport/tsh /usr/local/bin/tsh \
#   && tsh version

################################################################################
# grpc
################################################################################

# grpcurl
WORKDIR /devcontainer/build/grpcurl/
RUN iwr https://github.com/fullstorydev/grpcurl/releases/download/v1.9.1/grpcurl_1.9.1_linux_x86_64.tar.gz -outfile grpcurl.tar.gz \
    && tar xzf grpcurl.tar.gz \
    && Remove-Item grpcurl.tar.gz \
    && chmod +x ./grpcurl \
    && mv ./grpcurl /usr/local/bin/grpcurl \
    && grpcurl -version

# grpcui
WORKDIR /devcontainer/build/grpcui/
RUN iwr https://github.com/fullstorydev/grpcui/releases/download/v1.4.1/grpcui_1.4.1_linux_x86_64.tar.gz -outfile grpcui.tar.gz \
    && tar xzf grpcui.tar.gz \
    && Remove-Item grpcui.tar.gz \
    && chmod +x ./grpcui \
    && mv ./grpcui /usr/local/bin/grpcui \
    && grpcui -version

# protobuf libs
RUN apt-get install -y -q protobuf-compiler protobuf-compiler-grpc libprotobuf-dev

################################################################################
# tailscale
################################################################################

WORKDIR /devcontainer/build/tailscale/
RUN $tailscale = 'tailscale_1.106.5_amd64'; \
  curl -fsSLo "$tailscale.tgz" "https://pkgs.tailscale.com/stable/$tailscale.tgz" \
  && "260dac5f494b7cac5f15afcf52231295e225d7d4200d3cee5af8ba53bc6ccf60  $tailscale.tgz" | sha256sum --check \
  && tar -xzf "$tailscale.tgz" -C /usr/local/bin --strip-components=1 "$tailscale/tailscale" "$tailscale/tailscaled" \
  && Remove-Item "$tailscale.tgz" \
  && tailscale version \
  && tailscaled --version;

WORKDIR /devcontainer/build/headscale/
RUN curl -fsSLo ./headscale https://github.com/juanfont/headscale/releases/download/v0.29.8/headscale_0.29.8_linux_amd64 \
  && '4f55dc066924bdc234a4b300c7330df4fbd89d42ba180176b6335d4a3c19759b  ./headscale' | sha256sum --check \
  && install -m 0755 ./headscale /usr/local/bin/headscale \
  && Remove-Item ./headscale \
  && headscale version;

################################################################################
# mongodb
################################################################################

# community server
WORKDIR /devcontainer/build/mongodb-server/
RUN $mongoServer = 'mongodb-linux-x86_64-ubuntu2604-9.0.9'; \
  curl -fsSLo "$mongoServer.tgz" "https://fastdl.mongodb.org/linux/$mongoServer.tgz" \
  && "423da0b5c1d434e242a3f13baaacd21bacb3b636380ea8ddfb5a45eea2c99088  $mongoServer.tgz" | sha256sum --check \
  && tar -xzf "$mongoServer.tgz" -C /usr/local/bin --strip-components=2 "$mongoServer/bin/mongod" \
  && Remove-Item "$mongoServer.tgz" \
  && mongod --version;

# mongosh
WORKDIR /devcontainer/build/mongosh/
RUN $mongosh = 'mongosh-2.14.4-linux-x64'; \
  curl -fsSLo "$mongosh.tgz" "https://github.com/mongodb-js/mongosh/releases/download/v2.14.4/$mongosh.tgz" \
  && "1af802ab2bc0230487001d1920fd7ef36bce7088812958e24e84d2b42e36c81d  $mongosh.tgz" | sha256sum --check \
  && tar -xzf "$mongosh.tgz" -C /usr/local/bin --strip-components=2 "$mongosh/bin/mongosh" "$mongosh/bin/mongosh_crypt_v1.so" \
  && Remove-Item "$mongosh.tgz" \
  && mongosh --version;

# database tools (mongodump, mongorestore, mongoexport, mongoimport, mongostat, mongotop, mongofiles, bsondump)
WORKDIR /devcontainer/build/mongodb-database-tools/
RUN $tools = 'mongodb-database-tools-ubuntu2404-x86_64-100.20.1'; \
  curl -fsSLo "$tools.tgz" "https://fastdl.mongodb.org/tools/db/$tools.tgz" \
  && "20f43dcaa37f5a4841ac5a91da685a488a5ebbd81113c018e25a6b544cc350ea  $tools.tgz" | sha256sum --check \
  && tar -xzf "$tools.tgz" -C /usr/local/bin --strip-components=2 --wildcards '*/bin/*' \
  && Remove-Item "$tools.tgz" \
  && mongodump --version \
  && mongorestore --version;

# atlas cli
WORKDIR /devcontainer/build/mongodb-atlas/
RUN $atlas = 'mongodb-atlas-cli_1.60.3_linux_x86_64'; \
  curl -fsSLo "$atlas.tar.gz" "https://github.com/mongodb/mongodb-atlas-cli/releases/download/v1.60.3/$atlas.tar.gz" \
  && "dd0cda869a2568f6a88e5c7fcc9500b0bd363ca4ffe0f1ebc60d4dbe17d41ce0  $atlas.tar.gz" | sha256sum --check \
  && tar -xzf "$atlas.tar.gz" -C /usr/local/bin --strip-components=2 "$atlas/bin/atlas" \
  && Remove-Item "$atlas.tar.gz" \
  && atlas --version;

################################################################################
# postgres
################################################################################

RUN apt-get install -y -q postgresql-18 \
  && psql --version

################################################################################
# sqlite
################################################################################

RUN apt-get install -y -q sqlite3 \
  && sqlite3 --version;

################################################################################
# redis
################################################################################

RUN apt-get install -y -q redis \
  && redis-cli --version;

################################################################################
# kafka
################################################################################

RUN apt-get install -y -q kafkacat \
  && kcat -V;

WORKDIR /devcontainer/build/kafkactl/
RUN iwr https://github.com/deviceinsight/kafkactl/releases/download/v5.18.0/kafkactl_5.18.0_linux_amd64.tar.gz -outfile kafkactl.tar.gz \
    && tar xzf kafkactl.tar.gz \
    && Remove-Item kafkactl.tar.gz \
    && chmod +x ./kafkactl \
    && mv ./kafkactl /usr/local/bin/kafkactl \
    && kafkactl version;

################################################################################
# rabbitmq
################################################################################

RUN apt-get install -y -q rabbitmq-server \
    && rabbitmqctl version;

WORKDIR /devcontainer/build/rabbitmq/
RUN curl -fsSL https://github.com/rabbitmq/rabbitmqadmin-ng/releases/download/v2.35.0/rabbitmqadmin-2.35.0-x86_64-unknown-linux-musl -o rabbitmqadmin \
    && "8e87764f19e80339abd16f5617bcd9712ad7560b75e123d5e8b8d7922c11ab6e  rabbitmqadmin" | sha256sum -c \
    && install -m 0755 rabbitmqadmin /usr/local/bin/rabbitmqadmin \
    && rm rabbitmqadmin \
    && rabbitmqadmin --version;

################################################################################
# restic
################################################################################

RUN apt-get install -y -q restic \
  && restic version;

################################################################################
# solana
################################################################################

# erroring
# RUN curl --proto '=https' --tlsv1.2 -sSfL https://solana-install.solana.workers.dev | bash \
#   && /root/.cargo/bin/avm --version \
#   && /root/.cargo/bin/anchor --version \
#   && /root/.local/bin/surfpool --version \
#   && /root/.local/share/solana/install/active_release/bin/solana --version;

# solana cli
RUN curl -sSfL https://release.anza.xyz/stable/install | bash \
  && /root/.local/share/solana/install/active_release/bin/solana --version;

# anchor cli
RUN curl -sSfL https://raw.githubusercontent.com/otter-sec/anchor/master/avm/install | sh \
  && /root/.avm/bin/avm --version;

# surfpool cli
RUN curl --proto '=https' --tlsv1.2 -sSfL https://run.surfpool.run/ | bash \
  && /root/.local/bin/surfpool --version;

################################################################################
# sui
################################################################################

RUN curl -sSfL https://raw.githubusercontent.com/Mystenlabs/suiup/main/install.sh | sh \
  && /root/.local/bin/suiup --version \
  && /root/.local/bin/suiup install sui@testnet \
  && /root/.local/bin/sui --version;

################################################################################
# aptos
################################################################################

RUN curl -fsSL "https://aptos.dev/scripts/install_cli.sh" | sh \
  && /root/.local/bin/aptos --version;

################################################################################
# ethereum
################################################################################

# foundry
RUN curl -L https://foundry.paradigm.xyz | bash \
  && /root/.foundry/bin/foundryup --version \
  && /root/.foundry/bin/foundryup --install latest \
  && /root/.foundry/bin/forge --version \
  && /root/.foundry/bin/cast --version \
  && /root/.foundry/bin/anvil --version \
  && /root/.foundry/bin/chisel --version;

################################################################################
# aztec/noir
################################################################################

# # nargo
# RUN curl -fsSL https://raw.githubusercontent.com/noir-lang/noirup/refs/heads/main/install | bash \
#     && /root/.nargo/bin/noirup \
#     && /root/.nargo/bin/nargo --version

# # bb
# RUN apt-get install -y -q libc++-dev \
#     && curl -fsSL https://raw.githubusercontent.com/AztecProtocol/aztec-packages/refs/heads/master/barretenberg/bbup/install | bash \
#     && /root/.bb/bbup --noir-version 1.0.0-beta.2 \
#     && /root/.bb/bb --version

################################################################################
# cone (conductor1)
################################################################################
 
 WORKDIR /devcontainer/build/cone/
 RUN iwr https://github.com/ConductorOne/cone/releases/download/v0.0.41/cone-v0.0.41-linux-amd64.tar.gz -outfile cone.tar.gz \
   && tar xzf cone.tar.gz \
   && Remove-Item cone.tar.gz \
   && chmod +x cone \
   && mv cone /usr/local/bin/cone \
   && cone --version;

################################################################################
# finalization
################################################################################

USER root
ENTRYPOINT [ "/bin/pwsh", "-nop", "-nol", "-c"]
CMD [ "while ($true) {start-sleep 30}" ]
WORKDIR /
