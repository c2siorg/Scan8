FROM ubuntu:22.04

# Prevent interactive prompts during package installation
ENV DEBIAN_FRONTEND=noninteractive

# Installing pip and python
RUN apt-get update -y && \
    apt-get install -y python3-pip python3-dev && \
    pip3 install --upgrade pip && \
    apt-get clean && rm -rf /var/lib/apt/lists/*

# Working directory
WORKDIR /app

COPY entryPoint.sh /app/

# Copying required modules and files
COPY ./Dashboard /app/Dashboard

COPY ./Utilities /app/Utilities

COPY ./Coordinator /app/Coordinator

COPY .env /app/

# Installing required modules
RUN pip3 install -r Dashboard/requirements.txt -r Coordinator/requirements.txt

ENTRYPOINT ["/app/entryPoint.sh"]
