FROM eclipse-temurin:8-jre-jammy

RUN set -ex \
    && apt-get update \
    && apt-get install -y --no-install-recommends python3 libfindbin-libs-perl

RUN set -ex \
    && mkdir -p /opt/druid \
    && wget --tries=3 --waitretry=10 -O /tmp/druid.tar.gz \
       https://archive.apache.org/dist/druid/0.20.0/apache-druid-0.20.0-bin.tar.gz \
    && tar xz --strip-components 1 -C /opt/druid -f /tmp/druid.tar.gz \
    && rm /tmp/druid.tar.gz

COPY flag.txt /root/flag.txt

EXPOSE 8888
WORKDIR /opt/druid
CMD [ "/opt/druid/bin/start-nano-quickstart" ]
