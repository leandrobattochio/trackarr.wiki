## From v0.4 to v0.5

v0.5 makes SQLite the default database and keeps PostgreSQL as an option. It is not a breaking change: if you set `ConnectionStrings__PostgresConnection`, keep it and your database service as they are, and trackarr keeps using PostgreSQL and your data. If you ran the repository's `docker/docker-compose.yml`, which included PostgreSQL until v0.4, start that stack with `docker/docker-compose.postgres.yml` from now on (see [Installation](Installation)).

## From v0.3 to v0.4

v0.4 is a breaking release. Read the [v0.4 upgrade guide](https://github.com/leandrobattochio/trackarr/blob/main/docs/upgrade-0.4.md) before upgrading. In short:

- Every v0.3 plugin file is deleted on the first v0.4 start, custom plugins included, with no backup. Copy any custom plugin you want to keep before upgrading, and recreate it with **New Plugin** afterwards.
- The old plugin folder setting was removed; plugins now live under `Data__Directory/plugins`.
- Integrations and their snapshot history are kept. An integration whose plugin no longer exists shows **Plugin not found** until a plugin with that id exists again.
- An integration whose `baseUrl` is no longer listed by its plugin shows an error explaining how to fix it.
- Downgrading from v0.4 to v0.3 is not supported.

```mermaid
flowchart TD
    A["Copy your v0.3 custom plugin YAML files somewhere safe"] --> B["Update the image tag and remove the old plugin folder variable"]
    B --> C["First v0.4 start"]
    C --> D["Every *.yaml in Data__Directory and Data__Directory/templates is deleted, once"]
    D --> E["official/ is seeded from the image snapshot, then the startup download runs"]
    E --> F{"For each integration: does its plugin exist?"}
    F -- "Yes" --> G{"Is its baseUrl still listed by the plugin?"}
    G -- "Yes" --> H["Syncs as before, with its snapshot history"]
    G -- "No" --> I["Shows an invalid integration error: edit it and pick a listed base URL"]
    I --> H
    F -- "No" --> J["Shows Plugin not found and keeps its history"]
    J --> K["Recreate the plugin with New Plugin, using the same id"]
    K --> G
```
