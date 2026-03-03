# Base image - updated from debian:jessie (EOL) to debian:bookworm
FROM debian:bookworm-slim

WORKDIR /home/flask

COPY entryPoint.sh /home/flask/

# Installing ClamAV
RUN apt-get update -y && \
    apt-get install -y clamav clamav-daemon && \
    mkdir -p /run/clamav/ && \
    touch /run/clamav/clamd.pid && \
    touch /run/clamav/clamd.sock && \
    chmod -R 777 /run/clamav && \
    chmod a+rwx /var/log/clamav/ && \
    apt-get clean && rm -rf /var/lib/apt/lists/*

# Downloading latest virus definitions
RUN freshclam

ENTRYPOINT ["/home/flask/entryPoint.sh"]
