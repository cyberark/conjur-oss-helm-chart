FROM google/cloud-sdk

ARG HELM_VERSION=3.22.2
ARG KUBECTL_VERSION=v1.37.4

RUN mkdir -p /src
WORKDIR /src

# Install Docker client
# (keyring + sources.list.d: 'apt-key' and 'software-properties-common' are
# not available on current Debian releases)
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
                       ca-certificates \
                       curl \
                       gnupg2 \
                       wget && \
    distro="$(. /etc/os-release; echo $ID)" && \
    release="$(. /etc/os-release; echo $VERSION_CODENAME)" && \
    install -m 0755 -d /etc/apt/keyrings && \
    wget -q -O /etc/apt/keyrings/docker.asc "https://download.docker.com/linux/$distro/gpg" && \
    chmod a+r /etc/apt/keyrings/docker.asc && \
    echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/$distro $release stable" \
      > /etc/apt/sources.list.d/docker.list && \
    apt-get update && \
    apt-get install -y --no-install-recommends docker-ce-cli && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# Install Helm client
RUN wget https://get.helm.sh/helm-v${HELM_VERSION}-linux-amd64.tar.gz && \
    tar xvf helm-v${HELM_VERSION}-linux-amd64.tar.gz && \
    mv linux-amd64/helm /usr/local/bin/ && \
    rm helm-v${HELM_VERSION}-linux-amd64.tar.gz && \
    rm -rf linux-amd64

# Install Helm unittest plugin
RUN helm plugin install https://github.com/helm-unittest/helm-unittest.git

# Install Kubernetes client
RUN wget -O /usr/local/bin/kubectl https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl && \
    chmod +x /usr/local/bin/kubectl
