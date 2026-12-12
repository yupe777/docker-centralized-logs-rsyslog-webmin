FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive
ARG WEBMIN_PASSWORD=CambiarClaveSegura

RUN apt-get update && \
    apt-get install -y curl ca-certificates perl less procps net-tools iproute2 && \
    rm -rf /var/lib/apt/lists/*

RUN curl -o /tmp/webmin-setup-repo.sh https://raw.githubusercontent.com/webmin/webmin/master/webmin-setup-repo.sh && \
    sh /tmp/webmin-setup-repo.sh -f && \
    apt-get update && \
    apt-get install -y --install-recommends webmin && \
    /usr/share/webmin/changepass.pl /etc/webmin root "${WEBMIN_PASSWORD}" && \
    rm -rf /var/lib/apt/lists/*

EXPOSE 10000

CMD ["/usr/share/webmin/miniserv.pl", "--nofork", "/etc/webmin/miniserv.conf"]
