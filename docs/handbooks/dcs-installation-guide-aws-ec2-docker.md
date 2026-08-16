---
title: "DCS Installation Guide (AWS EC2 - Docker)"
category: "engineering"
summary: "This guide provides step‑by‑step instructions for installing and running the DCS Docker container on an Amazon Linux EC2 instance. It covers prerequisites, Docker installation, pulling the DCS image, container startup, useful Docker commands, network ports, and the upgrade process. Users can follow it to get a DCS service up and running quickly in AWS."
tags:
  - "aws"
  - "ec2"
  - "docker"
  - "dcs"
  - "installation"
  - "container"
  - "linux"
source_bucket: "docpipelinestack-documentsbucket9ec9deb9-obdb3nlcgwf4"
source_key: "handbooks/DCS_Installation_Guide_AWS_EC2_Docker.pdf"
source_type: "pdf"
source_bytes: 66618
ingested_at: "2026-08-16T15:55:04.908Z"
source_version_id: "qud3qTF24GhhvHXlLXhIQL9hvMuhmGsh"
pages: 3
---

# DCS Installation Guide (AWS EC2 - Docker)

This guide explains how to install and run the DCS container on an Amazon Linux EC2 instance using Docker.

## Prerequisites

- Amazon Linux EC2 Instance  
- Internet access  
- Docker Hub / GHCR access  
- AWS Security Group configured to allow required ports  

## 1. Install Docker

```bash
sudo dnf install docker -y
```

## 2. Start and Enable Docker

```bash
sudo systemctl start docker
sudo systemctl enable docker
```

## 3. Allow Docker for `ec2-user`

```bash
sudo usermod -aG docker ec2-user
```

Reconnect to the instance after running the command.

## 4. Verify Docker

```bash
docker -v
docker images
```

## 5. Pull the DCS Image

```bash
docker pull ghcr.io/vsg-development/dcs:0.12.0
```

## 6. Run the DCS Container

```bash
docker run -d \
  --name vsg-dcs \
  --restart unless-stopped \
  -p 1081:1081 -p 1082:1082 -p 1083:1083 -p 1084:1084 \
  -p 8081:8081 \
  -p 7200:7200 -p 7201:7201 \
  -p 7300:7300 -p 7305:7305 -p 7310:7310 -p 7315:7315 \
  -p 7301:7301/udp -p 7302:7302/udp -p 7303:7303/udp -p 7304:7304/udp \
  -v ~/dcs-data:/data \
  ghcr.io/vsg-development/dcs:0.12.0 \
  --with-sender \
  --with-receiver
```

### Verify Installation

```bash
docker ps
```

The `vsg-dcs` container should be listed with status **Up**.

## Useful Commands

- **View running containers**  
  ```bash
  docker ps
  ```
- **View all containers**  
  ```bash
  docker ps -a
  ```
- **View logs**  
  ```bash
  docker logs -f vsg-dcs
  ```
- **Stop DCS**  
  ```bash
  docker stop vsg-dcs
  ```
- **Start DCS**  
  ```bash
  docker start vsg-dcs
  ```
- **Restart DCS**  
  ```bash
  docker restart vsg-dcs
  ```
- **Remove container**  
  ```bash
  docker rm -f vsg-dcs
  ```
- **Remove image**  
  ```bash
  docker rmi ghcr.io/vsg-development/dcs:0.12.0
  ```

## Network Ports

| Port(s)        | Protocol | Purpose          |
|----------------|----------|------------------|
| 1081‑1084      | TCP      | DCS Services     |
| 8081           | TCP      | Web/API          |
| 7200‑7201      | TCP      | Communication    |
| 7300, 7305     | TCP      | Sender           |
| 7310, 7315     | TCP      | Receiver         |
| 7301‑7304      | UDP      | Media            |

## Updating DCS

```bash
docker stop vsg-dcs
docker rm vsg-dcs
docker pull ghcr.io/vsg-development/dcs:<new-version>
# Run the docker run command again with the new image version
```

Because `~/dcs-data` is mounted into the container, your persistent data is retained during upgrades.
