# Introduction

The program is packaged as a container and can be deployed with Docker Compose on a 64-bit Raspberry Pi. Docker Engine and the Docker Compose plugin must be installed.

## Deploy with Docker Compose

From the repository root on the Pi, prepare the configuration:

```bash
cd deploy/compose
cp .env.example .env
chmod 600 .env
```

Edit `.env` and set the HomeWizard hostname, QBus address, credentials and indicator names. Set `TZ` to the Pi's local time zone (for example, `Europe/Brussels`), since the application uses local time to pause overnight. The `.env` file is ignored by Git; keep it private. Compose accepts single-quoted values for passwords containing literal `$` characters. See the [configuration reference](../readme.md#configuration) for the available settings.

Start the service:

```bash
docker compose up -d
```

Verify that it is running:

```bash
docker compose ps
```

Troubleshoot:

```bash
docker compose logs -f
```

Run these commands from `deploy/compose`. The service restarts automatically after a reboot or failure. To stop it, run `docker compose down` from the same directory.

When migrating from Kubernetes, stop the existing deployment first to avoid running two instances against the same devices.

## Additional information

The application discovers the HomeWizard device using mDNS. The [Compose file](../deploy/compose/compose.yaml) therefore uses host networking; the Pi must be on a network that can reach the HomeWizard meter and QBus controller.
