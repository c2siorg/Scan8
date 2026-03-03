FROM ubuntu:22.04

# Prevent interactive prompts during package installation
ENV DEBIAN_FRONTEND=noninteractive

# Installing Python and ClamAV
RUN apt-get update -y && \
    apt-get install -y python3-pip python3-dev \
    clamav clamav-daemon && \
    mkdir -p /run/clamav/ && \
    touch /run/clamav/clamd.pid && \
    touch /run/clamav/clamd.sock && \
    chmod -R 777 /run/clamav && \
    chmod a+rwx /var/log/clamav/ && \
    pip3 install --upgrade pip && \
    apt-get clean && rm -rf /var/lib/apt/lists/*

# Running freshclam for downloading virus definitions
RUN freshclam

# Working directory
WORKDIR /app

# Copying script which will run python files and clamAV daemon
COPY entryPoint.sh /app/

# Copying required modules and files into the container
COPY ./Worker /app/Worker

COPY ./Utilities /app/Utilities

COPY .env /app/

# Installing modules
RUN pip3 install -r Worker/requirements.txt

ENTRYPOINT ["/app/entryPoint.sh"]
