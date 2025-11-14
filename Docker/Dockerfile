FROM alpine:latest

RUN apk add --update --no-cache python3 py3-pip && ln -sf python3 /usr/bin/python

# Install certbot
RUN pip3 install --no-cache --break-system-packages certbot

# Copy source code and install certbot-dns-azure from source
COPY . /tmp/certbot-dns-azure
WORKDIR /tmp/certbot-dns-azure
RUN pip3 install --no-cache --break-system-packages .

WORKDIR /