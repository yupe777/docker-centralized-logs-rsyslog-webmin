FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && \
    apt-get install -y rsyslog && \
    rm -rf /var/lib/apt/lists/* && \
    mkdir -p /var/log/remote

COPY rsyslog.conf /etc/rsyslog.d/10-remote.conf

EXPOSE 514/udp

CMD ["rsyslogd", "-n"]
