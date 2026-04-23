FROM ubuntu:20.04

ENV DEBIAN_FRONTEND=noninteractive

RUN set -ex \
    && apt-get update -o Acquire::Retries=5 \
    && apt-get -y install --no-install-recommends gcc make lsb-base openssh-server python3 wget ca-certificates \
    && wget -O /tmp/sudo_1.8.31-1ubuntu1_amd64.deb http://security.ubuntu.com/ubuntu/pool/main/s/sudo/sudo_1.8.31-1ubuntu1_amd64.deb \
    && apt-get -y install /tmp/sudo_1.8.31-1ubuntu1_amd64.deb \
    && rm -f /tmp/sudo_1.8.31-1ubuntu1_amd64.deb

# Clean up the package lists to reduce the image size
RUN apt-get clean && \
    rm -rf /var/lib/apt/lists/*

COPY sshd_config /etc/ssh/sshd_config
# hardcoded password from a dictionary
RUN useradd -ms /bin/bash student
SHELL ["/bin/bash", "-o", "pipefail", "-c"]
RUN echo "student:password" | chpasswd
