
# YSP-YAN ARM64 Docker Deployment

## Project

- Project: YSP-YAN
- Repository: https://github.com/1dok/YSP-YAN
- Deployment branch: arm64-deploy
- Target platform: OpenWrt router
- Operating system: iStoreOS
- Architecture: linux/arm64

## Docker Image

- Image: ghcr.io/1dok/ysp-yan:latest
- Container name: ysp-yan
- HTTP port: 8787
- Network mode: host

## Persistent Data

The container uses the following bind mount:

- Host directory: ./data
- Container directory: /data

The application stores its channel configuration in:

- /data/channels.yaml

The application initializes the default channel configuration when needed.

The host-side data directory is persistent across container recreation and image updates.

## Runtime Configuration

The container starts with:

- Host: 0.0.0.0
- Port: 8787
- Channels directory: /data

## Deployment

Create a deployment directory and place the following files inside it:

- docker-compose.yml

Start the service:

    docker compose up -d

Check the container:

    docker ps

View logs:

    docker logs -f ysp-yan

Open the service:

    http://ROUTER_IP:8787

## Update Policy

The Docker image is built for linux/arm64 and published to GitHub Container Registry.

Update the image manually:

    docker compose pull
    docker compose up -d

The deployment is not automatically updated when a new image is published.

## Network Ports

| Service | Bind Address | Port |
|---|---|---|
| HTTP API | 0.0.0.0 | 8787 |

## Notes

- The container uses host networking.
- No Docker port mapping is required.
- Channel configuration is persisted on the host.
- The deployment is intended for ARM64 devices.
- Hardware validation should be performed separately.
