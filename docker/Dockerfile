# Stage 1: Build
FROM ubuntu:22.04 AS builder
MAINTAINER Arthur Cadore <mail@arthurcadore.name>
ENV DEBIAN_FRONTEND=noninteractive

# Instala dependências de build
RUN apt-get update && apt-get install -y \
    build-essential autoconf automake libtool pkg-config git \
    libpcre2-dev libssl-dev zlib1g-dev libpam0g-dev \
    libldap2-dev libradcli-dev \
    libcurl4-openssl-dev libc-ares-dev libsctp-dev \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /usr/src
RUN git clone https://github.com/MarcJHuber/event-driven-servers.git \
    && cd event-driven-servers \
    && git checkout 447e14439d087345ec65061305c4d6a341fcd1b0

WORKDIR /usr/src/event-driven-servers
RUN ./configure tac_plus-ng \
    && make \
    && make install

# Stage 2: Runtime
FROM ubuntu:22.04
MAINTAINER Arthur Cadore <mail@arthurcadore.name>
ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y \
    libpcre2-8-0 libssl3 zlib1g libpam0g libldap-2.5-0 \
    libcurl4 libc-ares2 libsctp1 supervisor \
    && rm -rf /var/lib/apt/lists/*

COPY --from=builder /usr/local/sbin /usr/local/sbin
COPY --from=builder /usr/local/lib /usr/local/lib
RUN ldconfig

COPY --from=builder /usr/local/etc/mavis /usr/local/etc/mavis
VOLUME ["/etc/tacacs", "/var/log/tacacs"]
WORKDIR /etc/tacacs

EXPOSE 49

COPY ./docker/supervisord.conf /etc/supervisor/conf.d/tac_plus.conf
CMD ["/usr/bin/supervisord", "-c", "/etc/supervisor/conf.d/tac_plus.conf"]
