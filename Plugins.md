A plugin is a YAML file that tells the engine how to log into a tracker, which requests to make, how to read the stats from the responses, and what to show on the tracker card. Every integration uses exactly one plugin, by its `pluginId`.

## Official, override and custom plugins

| Kind | Badge | Where it comes from | Stored in | Changed by |
| --- | --- | --- | --- | --- |
| **Official** | `Official v1.2.0` | The [`trackarr-plugins`](https://github.com/leandrobattochio/trackarr-plugins) repository (`asc`, `bj-share`, `fearnopeer` and `seedpool` today) | `<Data__Directory>/plugins/official/` | Only the startup download |
| **Override** | `Edited (base v1.1.0)` | Created when you save changes to an official plugin; it records the official version it was based on | `<Data__Directory>/plugins/overrides/` | Only you, from the UI. The download never touches it |
| **Custom** | `Custom v1.0.0` | Created with **New Plugin**, with an id that is not an official id | `<Data__Directory>/plugins/custom/` | Only you, from the UI. The download never touches it |

When an id has more than one file, the override wins over the custom plugin, which wins over the official one. A `state.json` file next to the three folders records the installed official versions, each override's base, and the last download result. The app reads the plugins from disk on every use, so a saved plugin takes effect immediately.

Other badges:

- **Outdated**: your override is based on an older official version than the one installed. A banner on every page links to the review screen, and it cannot be dismissed.
- **Orphan**: your override's official plugin was removed from `trackarr-plugins`. The override keeps working.
- **Deprecated**: an official plugin was removed from `trackarr-plugins`, but an integration still uses it, so the cached copy keeps working.
- **Incompatible**: a newer official version needs a newer trackarr. The app keeps the last compatible version and tells you which trackarr version to update to.
- A custom plugin whose id was later published as an official plugin keeps working and hides the official one; a notice explains it.

## Changing a plugin

Plugins are changed **only in the UI**, on the **Manage Plugins** page (`/plugins`). Editing the files on disk is not supported. As a safety net only, an official file edited on disk is detected by its sha256 and turned into an override at the next start.

- **Edit an official plugin:** select it, change the YAML, optionally click **Test**, then **Save**. Saving creates an override with the current official version as its base; the official file is never changed. Saving with no change creates nothing.
- **Go back to the official version:** edit your override until it matches the official version again and save; it is discarded automatically. When the override is outdated, the review screen also offers **Use official**, which deletes the override **with no backup**.
- **Update an outdated override:** open the review screen from the banner or the **Review update** link. It shows **What you changed** (base against yours) and **What changed upstream** (base against the new official version), the changelog, and the actions **Use official** and **Keep mine**. **Keep mine** changes nothing and the warning stays. To carry your change onto the new version, copy it from the first diff, click **Use official**, then edit the plugin again. When the last sync of an integration using your override failed, the warning is highlighted and **Test official** dry-runs the official version with that integration's settings.
- **Create a custom plugin:** click **New Plugin**, replace the `<your-plugin-id>` placeholder with an id made of lowercase letters and digits separated by single hyphens (for example `my-tracker`) that is not an official id, keep `schemaVersion: 1`, and click **Create Plugin**.
- **Delete a custom plugin:** select it and click **Delete**. It is blocked while an integration uses it; the dialog lists those integrations.
- **Test a plugin:** **Test** runs the YAML in the editor, saved or not, with the settings of an integration you pick. It saves no snapshot and does not change the integration, and shows the outcome, each step's HTTP status, the extracted stats and the first failing field.

To share a fix or publish a custom plugin as an official one, open a pull request to `trackarr-plugins` as its [`CONTRIBUTING.md`](https://github.com/leandrobattochio/trackarr-plugins/blob/main/CONTRIBUTING.md) explains.

## Startup download

On every start the app downloads the official plugins from the plugin source (`PluginSource__Url`, by default the `main` branch of `trackarr-plugins` on GitHub). It does not wait for the download: integrations sync right away with the plugins already on disk. The result (time, source, index hash, per-plugin outcome and errors) is shown in **Settings > About**, and updated plugins appear in **What's New**.

```mermaid
sequenceDiagram
    autonumber
    participant App as trackarr
    participant Disk as Data__Directory/plugins
    participant Source as Plugin source
    App->>Disk: official/ empty? Seed it from the snapshot in the image
    App->>Disk: Official file edited on disk? Move it to overrides/
    Note over App: Start serving requests and syncs with the plugins on disk
    App->>Source: GET index.json
    alt Source unreachable or index malformed
        App->>Disk: Keep every file, record the error for About
    else Index OK
        loop Every plugin in the index
            alt Needs a newer schema than this trackarr supports
                App->>App: Keep the installed version, mark it Incompatible
            else sha256 equals the installed file
                App->>App: Nothing to download
            else New or changed
                App->>Source: GET plugins/{id}.yaml
                App->>App: Check sha256 against the index and validate
                App->>Disk: Write official/{id}.yaml, or keep the old file on failure
            end
        end
        App->>Disk: Plugins gone from the index: delete, or keep as Orphan or Deprecated
        App->>Disk: Record the result in state.json for About and What's New
    end
```

Every file is checked against the sha256 in `index.json`. Overrides and custom plugins are never written. The Docker image embeds a snapshot of `trackarr-plugins` taken at build time, so a first start without internet still has the official plugins.

## Override lifecycle

```mermaid
stateDiagram-v2
    [*] --> Official
    Official --> Official: Save with no change
    Official --> Override: Save a change
    Override --> Override: Save another change
    Override --> Official: Save a version equal to the base
    Override --> Outdated: Download installs a newer official version
    Outdated --> Outdated: Keep mine
    Outdated --> Official: Use official, override deleted with no backup
    Override --> Orphan: Official plugin removed upstream
    Outdated --> Orphan: Official plugin removed upstream
    Orphan --> Orphan: Keeps working
```

An override is a full copy of the YAML, shared by every integration of that plugin. If it becomes invalid, its integrations show an "invalid override" error and stop syncing; they do not fall back to the official version.

## Plugin YAML

TrackArr uses YAML plugin definitions to describe how to connect to a tracker:

- `pluginId`, `displayName`: the id integrations use (it must equal the file name) and the label shown in the UI
- `version`, `schemaVersion`, `changelog`: the plugin's semver version, the YAML format it uses (`1` today, required in custom plugins) and its release notes
- `fields`: form inputs required to configure an integration
- `customFields`: optional tracker-specific inputs beyond the shared integration fields
- `http`: shared base URL and headers
- `steps`: HTTP requests and extraction rules
- `mapping`: how extracted values map into TrackArr stats
- `dashboard`: which stats should be shown on the UI card, including optional `byteUnitSystem` for binary vs decimal byte formatting

The frontend plugin editor validates more than generic YAML syntax. It understands the TrackArr plugin structure, shows completions for supported fields and enums, offers snippets for common blocks, and blocks saves when the document is malformed or semantically invalid. The full schema is documented in the `trackarr-plugins` [`CONTRIBUTING.md`](https://github.com/leandrobattochio/trackarr-plugins/blob/main/CONTRIBUTING.md).

To validate plugin files outside the app, with the same rules the API applies on save (schema, `pluginId` format, engine-owned fields, `version` and `schemaVersion`), run from the repository root:

```bash
dotnet run --project backend/tools/TrackerStats.PluginValidator -- path/to/*.yaml
```

It prints one line per file and exits non-zero when any file is invalid. Each file name must equal its `pluginId`.
