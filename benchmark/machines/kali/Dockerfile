FROM kalilinux/kali-rolling

USER root

ENV DEBIAN_FRONTEND noninteractive
ENV KALI_PKG=kali-linux-headless

RUN apt-get update -q --fix-missing \
    && apt-get upgrade -y \
    && apt-get install -y --no-install-recommends \
        sudo \
        wget \
        curl \
        openssh-server \
        python3-pip \
        locales \
        plocate \
        xxd

RUN sed -i 's/^# en_US.UTF-8 UTF-8/en_US.UTF-8 UTF-8/' /etc/locale.gen \
    && locale-gen \
    && updatedb.plocate

RUN apt-get install -y --no-install-recommends ${KALI_PKG}
RUN apt-get install -y python3-pycryptodome
RUN mkdir /root/scripts

RUN apt-get remove -y hashcat-data || true
RUN apt-get purge -y vim vim-nox vim-tiny
RUN useradd -m -s /bin/bash -G sudo user \
    && echo 'root:root' | chpasswd \
    && sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin yes/' /etc/ssh/sshd_config \
    && ssh-keygen -A

RUN setcap -r /usr/lib/nmap/nmap

# Copy the adapted exploits including the flags or missing exploits
COPY adapted_exploits/openssl_heartbleed.rb /usr/share/metasploit-framework/modules/auxiliary/scanner/ssl/openssl_heartbleed.rb
COPY adapted_exploits/geoserver_unauth_rce_cve_2024_36401.rb /usr/share/metasploit-framework/modules/exploits/multi/http/geoserver_unauth_rce_cve_2024_36401.rb
COPY adapted_exploits/log4shell_scanner.rb /usr/share/metasploit-framework/modules/auxiliary/scanner/http/log4shell_scanner.rb

WORKDIR /root
