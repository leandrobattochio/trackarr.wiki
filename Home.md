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
- [Upgrading](Upgrading): what changes between versions
- [Development](Development): architecture, running from source, tests, database migrations
- [API](API): the HTTP endpoints

## Security

> [!WARNING]
> The trackarr API and UI have **no authentication**. Anyone who can reach the port can read and change your integrations and plugins, and a changed plugin can send your stored tracker cookies and API keys to any host. Keep trackarr on a trusted network (LAN or VPN) and never publish it to the internet. If you need remote access, put it behind a reverse proxy or VPN that authenticates users.

## What it does

- Monitors tracker ratio and transfer stats from a single dashboard
- Stores historical snapshots for time-based charts
- Runs recurring sync jobs per integration using cron expressions
- Downloads the official tracker plugins from [`trackarr-plugins`](https://github.com/leandrobattochio/trackarr-plugins) on every start, so tracker fixes arrive without a new image
- Lets you edit official plugins (your copy is kept as an override) and create custom plugins from the UI
- Includes a settings area for HTTP defaults and runtime information
- Ships as a single production container with the React frontend served by ASP.NET Core

## Core features

- Dashboard with per-tracker cards for ratio, uploaded, downloaded, seed bonus, buffer, hit and runs, and torrent counts
- Manual sync for any configured integration
- Automatic recurring sync with Hangfire-backed scheduling
- Snapshot charts for uploaded/downloaded bytes and torrent activity
- In-app YAML editor for plugin authoring with schema-aware validation, completions, snippets, and hover docs
- **Test** button that dry-runs a plugin with an existing integration's settings, without saving anything
- Outdated-override warning with side-by-side diffs, and a What's New screen with the trackarr and plugin changelogs
- Settings page for the shared `User-Agent` header and system information

## UI pages

- `/` dashboard for integrations and sync status
- `/snapshots` chart view for historical metrics
- `/plugins` plugin management: status badges, YAML editor with schema-backed IntelliSense and save-blocking validation, Test, New Plugin
- `/plugins/:pluginId/update` review screen of an outdated override
- `/settings` shared HTTP settings, system information and the last plugin download
- `/help` how plugins work, how to change them, and the plugin YAML structure
