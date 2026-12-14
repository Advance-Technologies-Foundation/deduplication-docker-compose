# Creatio Deduplication (bulk duplicate search) — Docker Compose

This repository contains the Docker Compose files that deploy the Creatio bulk duplicate search service (Deduplication) for on-site Creatio installations.

Download the files from the [latest release](https://github.com/Advance-Technologies-Foundation/deduplication-docker-compose/releases/latest). For Kubernetes, use the [Helm chart](https://github.com/Advance-Technologies-Foundation/deduplication-helm/releases/latest).

## Before you start

- Global Search must be installed first. Deduplication reads the Elasticsearch index that Global Search builds.
- You need Docker with the Compose plugin.
- The images are in `registry.creatio.com`. Log in with the credentials you received from Creatio: `docker login registry.creatio.com`.

The stack runs MongoDB, RabbitMQ and Redis together with the service containers.

## Install

1. Download and unpack the release, then go to the `compose` folder.
2. Edit `.env`:
   - `ELASTICSEARCH_URI`, `ELASTICSEARCH_LOGIN` and `ELASTICSEARCH_PASSWORD`: the Elasticsearch that Global Search uses.
   - Replace every `*_change_me` password and `RABBITMQ_ERLANG_COOKIE` with your own values. Each password also appears inside a connection string in the same file: `REDIS_CACHE_OPTIONS_CONNECTION_STRING`, `RABBITMQ_URI` and `MONGODB_CONNECTION_STRING`. Change it in both places.
   - `WEB_API_PORT`: the port Creatio uses to reach the service (default `8086`).
   - Leave `DOCKER_TAG` as it is: it is the release version.
3. Start the containers:
   ```sh
   docker compose up -d
   ```
4. Check that all containers are running:
   ```sh
   docker ps --filter "label=service=dd" --format "table {{.Names}}\t{{.Status}}"
   ```

Then configure Creatio as described in the [Creatio Academy article on bulk duplicate search](https://academy.creatio.com/docs/8.x/setup-and-administration/on-site-deployment/containerized-components/bulk-duplicate-search): set the `DeduplicationWebApiUrl` system setting to `http://<host>:<WEB_API_PORT>` and enable the deduplication features.

## Security

The web API has no authentication of its own. Allow access to `WEB_API_PORT` only from the Creatio application servers.

## Upgrading

### From 3.0.x

The new release runs newer MongoDB and RabbitMQ versions that cannot open the 3.0.x data, so it starts with empty volumes. Duplicate search results found by 3.0.x are lost: run the deduplication tasks again after the upgrade.

1. Wait until no deduplication task is running in Creatio.
2. In the old `compose` folder, stop the 3.0.x stack and delete its volumes:
   ```sh
   docker compose down -v
   ```
   The old and new stacks use the same volume names. If you keep the old volumes, the new MongoDB and RabbitMQ containers fail to start.
3. Install the new release as described above.

### Between 6.x versions

Stop the workers before you start the new version, then start the whole stack:

```sh
docker compose stop data-service search-worker deletion-worker confirmation-worker cleaner task-worker preparation-worker task-diagnostic-worker
# set DOCKER_TAG in .env to the new version
docker compose up -d
```
