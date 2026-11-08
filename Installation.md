## Docker Compose

TrackArr runs as a single container. It keeps its data in a SQLite file in the data volume, so it needs no database server. A minimal `docker-compose.yml` can look like this:

```yaml
services:
  trackarr:
    image: ghcr.io/leandrobattochio/trackarr:v0.5.0
    container_name: trackarr
    restart: unless-stopped
    ports:
      - "3012:3000"
    environment:
      ASPNETCORE_ENVIRONMENT: Production
      Hangfire__Directory: /data
      Data__Directory: /data
      APP_TIMEZONE: America/Sao_Paulo
      TZ: America/Sao_Paulo
    volumes:
      - /mnt/user/appdata/trackarr:/data
```

Adjust the host volume path, published port, timezone, and image tag to fit your environment. Every setting is listed under [Configuration](Configuration). To keep the data in PostgreSQL instead, read [Using PostgreSQL](Using-PostgreSQL).


## Build the image from the repository

The Docker setup builds the frontend, publishes the backend and starts the API container, with its data in SQLite in the data volume.

```powershell
cd docker
docker compose up --build
```

`docker/docker-compose.postgres.yml` is the same setup with a PostgreSQL container for the application data (see [Using PostgreSQL](Using-PostgreSQL)):

```powershell
cd docker
docker compose -f docker-compose.postgres.yml up --build
```

Until v0.4, `docker-compose.yml` ran PostgreSQL. If you started that stack from this folder, start it with `docker-compose.postgres.yml` from now on: it uses the same service, container and volume names, so it finds your PostgreSQL data. The plain `docker-compose.yml` would start trackarr empty on SQLite (your PostgreSQL volume is left as it is).

The build downloads the latest `trackarr-plugins` `main` into the image and checks every file against its `index.json`, so it needs access to GitHub. The `PLUGIN_SOURCE_URL` build argument (ending with `/`) points it at a fork or mirror.

## Defaults

Default runtime values:

- App URL: `http://localhost:3000`
- Persistent data volume: `trackarr_data`
- Internal data directory: `/data`
- Default timezone: `America/Sao_Paulo`

The environment variables are listed under [Configuration](Configuration).

Storage layout:

- SQLite (`<Data__Directory>/trackarr.db`) stores the main application data, or PostgreSQL when `ConnectionStrings__PostgresConnection` is set
- Hangfire stores job data in a SQLite file under `Hangfire__Directory`
- Plugin definitions are read from `Data__Directory/plugins` (`official/`, `overrides/`, `custom/` and `state.json`)

## Data storage

By default TrackArr stores:

- application data in a SQLite file, `<Data__Directory>/trackarr.db`, or in PostgreSQL when `ConnectionStrings__PostgresConnection` is set
- Hangfire job state in a separate SQLite database, whichever database holds the application data
- plugin YAML files on disk

In Docker, `trackarr.db`, the Hangfire files and the plugin definitions (`/data/plugins`) all live under `/data`, so they persist with the mounted volume. **Settings > About** shows the database in use and, for SQLite, the file path.

SQLite runs in WAL mode, so `trackarr.db` comes with `trackarr.db-wal` and `trackarr.db-shm` files while the app runs. To back it up, stop the container and copy the data folder. trackarr has no backup feature.

If `trackarr.db` is damaged, startup stops with:

```text
Database file /data/trackarr.db is corrupt. Restore it from a backup, or delete it to start over.
```
