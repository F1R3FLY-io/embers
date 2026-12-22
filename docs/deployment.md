# Run Embers

Use disposable networks for development. Startup can deploy contracts and propose blocks.
Keep credentials and environment files outside version control.
Use the [workspace guide](../README.md#rust-checks) to prepare a local Rust build.

## Local node clusters

The [Compose file](../docker/docker-compose.yaml) starts separate mainnet and testnet clusters using the [Scala node image](https://hub.docker.com/r/f1r3flyindustries/f1r3fly-scala-node).
Each cluster has a validator and a read node.
The optional `state-sync` and `multiple-networks` profiles start additional services.
The default stack does not start the Embers API.

1. Obtain `docker/.env` from the development network operator. This file is outside version control.
2. From the repository root, validate the configuration without printing environment values.

   ```sh
   docker compose --file docker/docker-compose.yaml --project-name embers config --quiet
   ```

3. Check that no other session uses the Compose project `embers`. The start task recreates containers.
4. Run `cargo make docker-up`.
5. Wait for both validators and both observers to become available.
6. In another terminal at the repository root, run `cargo make embers run`.

The [local run task](../packages/embers/Makefile.toml) uses development settings and listens on IPv6 loopback at port 8080.
The [Python client fixture](../packages/embers/tests/conftest.py) uses the same address.
Check readiness with `curl --fail 'http://[::1]:8080/api/service/ready'`.
Open `/swagger-ui/index.html` on the API server to inspect the routes.

After testing, stop the API. Run `cargo make docker-down` from the repository root to stop the local clusters.

## Backend container

For a separate deployment, provide two networks and an environment file outside the checkout.
The [Embers images](https://hub.docker.com/u/f1r3flyio) include the backend and frontend.
Use addresses that the container can reach. Container loopback refers to the container itself.

The [configuration loader](../packages/embers/src/configuration.rs) reads the prefix `EMBERS__` and separates nested fields with `__`.
For example, the mainnet observer HTTP setting is `EMBERS__MAINNET__OBSERVER_URL`.
The [backend image](../docker/embers.dockerfile) sets the listen address, port 3000 and log level.

| Prefix | Required fields after the prefix |
| --- | --- |
| `EMBERS__` | `ADDRESS`, `PORT`, `LOG_LEVEL`, `AES_ENCRYPTION_KEY` |
| Both `EMBERS__MAINNET__` and `EMBERS__TESTNET__` | `DEPLOY_SERVICE_URL`, `PROPOSE_SERVICE_URL`, `VALIDATOR_WS_API_URL`, `OBSERVER_URL`, `OBSERVER_WS_API_URL`, `SERVICE_KEY` |
| `EMBERS__MAINNET__` only | `WALLETS_ENV_KEY`, `AGENTS_ENV_KEY`, `AGENTS_TEAMS_ENV_KEY`, `OSLFS_ENV_KEY` |
| `EMBERS__TESTNET__` only | `ENV_KEY` |

Supply a hex-encoded 32-byte encryption key.
Use the validator for deploy and propose requests. Provide separate validator and observer WebSocket URLs.
Set `EMBERS_ENV_FILE` in your shell to the path of the private environment file.

```sh
docker run --env-file "$EMBERS_ENV_FILE" -p 3000:3000 f1r3flyio/embers:latest
```

Check the [readiness endpoint](../packages/embers/src/api/service/endpoints.rs) at `/api/service/ready`.
The [server](../packages/embers/src/main.rs) also exposes the schema at `/swagger-ui/openapi.json`.

## Frontend container

Set `API_URL` to the backend URL that the browser can reach.
This example assumes that the browser runs on the Docker host.

```sh
docker run -p 8080:80 -e API_URL=http://localhost:3000 f1r3flyio/embers-frontend:latest
```

Open `http://localhost:8080` in the browser.
Stop any local API that already uses port 8080 before starting this container.
