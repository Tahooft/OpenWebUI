# Open WebUI

Docker Compose configuration for running Open WebUI with Ollama on the same
Linux host.

## Requirements

- Docker Engine with the Docker Compose plugin
- Ollama running on the host and listening at `127.0.0.1:11434`

This setup uses host networking so Open WebUI can reach host Ollama at
`127.0.0.1`. Open WebUI is available at <http://localhost:3000>.

## Start

```sh
docker compose up -d
docker compose logs -f open-webui
```

Stop the service with `docker compose down`. The named volume containing
Open WebUI's data is retained. Avoid `docker compose down --volumes` unless
you intend to delete that data.

## Data and upgrades

Open WebUI stores its application data in the `open-webui` named volume. Back
up this volume before upgrading. The image is pinned to a release; to upgrade,
change the image tag in `docker-compose.yaml`, then run:

```sh
docker compose pull
docker compose up -d
```

The Compose file currently limits the Open WebUI container to 2 CPUs and 4 GB
of memory. Ollama runs on the host, so those container limits do not apply to
Ollama.
