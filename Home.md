trackarr is a self-hosted dashboard for private tracker monitoring. It lets you register tracker integrations, sync stats manually or on a schedule, keep historical snapshots, and define new tracker connectors through YAML instead of hard-coded backend logic.

## Pages

- [Installation](Installation): Docker Compose, building the image, data storage and backups
- [Configuration](Configuration): every setting and environment variable
  - [Using PostgreSQL](Using-PostgreSQL): the optional PostgreSQL database, startup failures, moving between SQLite and PostgreSQL
  - [Proxies](Proxies): reaching a tracker through an HTTP or SOCKS proxy
- [Plugins](Plugins): official, override and custom plugins, and the plugin YAML
  - [Managing plugins](Managing-Plugins): editing, testing and creating plugins in the UI
  - [Plugin updates](Plugin-Updates): the download of the official plugins on every start
  - [Writing a plugin](Writing-a-Plugin): UNIT3D, JSON APIs and HTML regexes explained, and how to send a plugin as a pull request
  - [Plugin reference](Plugin-Reference): every key of the plugin YAML, plugin bases and the version rules
- [Upgrading](Upgrading): what changes between versions
- [Development](Development): architecture, running from source, tests, database migrations
- [API](API): the HTTP endpoints

## Security

> [!WARNING]
> The trackarr API and UI have **no authentication**. Anyone who can reach the port can read and change your integrations and plugins, and a changed plugin can send your stored tracker cookies and API keys to any host. Keep trackarr on a trusted network (LAN or VPN) and never publish it to the internet. If you need remote access, put it behind a reverse proxy or VPN that authenticates users.

## Features

- Dashboard with a card per tracker: ratio, uploaded, downloaded, seed bonus, buffer, hit and runs, and torrent counts
- Manual sync of any integration, and recurring syncs on a cron schedule per integration, run by Hangfire
- Historical snapshots, with charts of uploaded and downloaded bytes and torrent activity
- Official tracker plugins downloaded from [`trackarr-plugins`](https://github.com/leandrobattochio/trackarr-plugins) on every start, so tracker fixes arrive without a new image
- In-app YAML editor with schema-aware validation, completions, snippets and hover docs. Saving an official plugin keeps your copy as an override; **New Plugin** creates a custom one
- **Test** button that dry-runs a plugin with an existing integration's settings, without saving anything
- Outdated-override warning with side-by-side diffs, and a What's New screen with the trackarr and plugin changelogs
- Settings page for the shared `User-Agent` header and system information
- A single production container: ASP.NET Core serves the API and the React frontend

## UI pages

- `/` dashboard for integrations and sync status
- `/snapshots` chart view for historical metrics
- `/plugins` plugin management: status badges, YAML editor with schema-backed IntelliSense and save-blocking validation, Test, New Plugin
- `/plugins/:pluginId/update` review screen of an outdated override
- `/settings` shared HTTP settings, system information and the last plugin download
- `/help` how plugins work, how to change them, and the plugin YAML structure
