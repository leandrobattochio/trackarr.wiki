The API has **no authentication** (see [Home](Home#security)): keep it on a trusted network.

Main endpoints:

- `GET /api/integrations`
- `POST /api/integrations` (`{ pluginId, payload, proxyId? }`; `proxyId` is also on `PUT` and in every integration response)
- `PUT /api/integrations/{id}`
- `DELETE /api/integrations/{id}`
- `POST /api/integrations/{id}/sync`
- `GET /api/integrations/{id}/snapshots`
- `GET /api/snapshots?integrationId=...`
- `GET /api/plugins`
- `GET /api/plugins/{pluginId}`
- `POST /api/plugins`
- `PUT /api/plugins/{pluginId}` (saving an official plugin writes an override)
- `DELETE /api/plugins/{pluginId}` (custom plugins only; `409` with the integrations that use it)
- `DELETE /api/plugins/{pluginId}/override` (Use official)
- `GET /api/plugins/{pluginId}/diff` (base, your override, the latest official version and the changelog since the base)
- `POST /api/plugins/test` (dry run: `{ integrationId, yaml }` or `{ integrationId, useOfficial: true }`)
- `GET /api/proxies` (the password is never returned; `hasPassword` says whether one is stored)
- `POST /api/proxies` and `PUT /api/proxies/{id}` (`{ name, type: "http" | "socks4" | "socks5", host, port, username, password }`; on update a `null` password keeps the stored one and `""` clears it)
- `DELETE /api/proxies/{id}` (`409` with the integrations that use it)
- `POST /api/proxies/test` (`{ id?, proxy }`: requests `Proxies:TestUrl` through the proxy; with `id`, a `null` password uses the stored one)
- `GET /api/settings`
- `PUT /api/settings`
- `GET /api/about`
- `GET /api/about/plugin-download` (result of the last startup download)
- `GET /api/app-releases?since=<last-read version>` (installed version, latest GitHub release, `updateAvailable`, release notes after `since` up to the installed version; `status: unavailable` when GitHub cannot be reached)
- `GET /api/whats-new` (unread app releases since v0.4.0, unread plugin updates and `shouldAutoOpen`; the read state is stored in the database, so every browser shares it)
- `POST /api/whats-new/read` (marks everything up to now as read)

Plugin create/update requests use raw YAML in the request body. A dry run uses the integration's settings but saves no snapshot and does not change the integration; it returns the outcome, each step's HTTP status and path (no query string, secrets masked), the extracted stats and the first failing field.
