Some trackers must be reached through a VPN or a specific proxy. trackarr can send each tracker's requests through its own proxy, the way Prowlarr does: you keep a list of proxies, and each integration picks one, or none.

> Proxies arrive in the release after v0.5.1.

## Add a proxy

Open **Settings > Proxies** and click **Add proxy**:

| Field | Notes |
| --- | --- |
| Name | Shown in the integration's **Proxy** field. Must be unique. |
| Type | **HTTP**, **SOCKS4** or **SOCKS5**. |
| Host and Port | The proxy's address, with no scheme or path, for example `10.0.0.2` and `1080`. |
| Username and Password | Optional. HTTP proxies get them as Basic authentication, SOCKS5 as username/password authentication, SOCKS4 as its user id. |

**Test** sends a request to `https://github.com/` through the proxy (the `Proxies__TestUrl` setting changes that address) and shows whether it answered. A saved proxy is tested with its stored password unless you type a new one.

The password is never sent back to the browser. When you edit a proxy, leave the password empty to keep the saved one. Removing the username removes the password too.

## Use it in an integration

Edit the integration (or pick it when adding one) and choose the proxy in the **Proxy** field. From then on:

- its scheduled and manual syncs go through the proxy;
- **Test** on the Manage Plugins page goes through it too, when you pick that integration.

Everything else trackarr requests, the plugin download from `trackarr-plugins` and the GitHub release check, never uses a proxy.

## Host names: SOCKS4 or SOCKS5

As in Sonarr, **SOCKS4** resolves the tracker's host name on the trackarr machine and sends the IP address to the proxy. **SOCKS5** sends the host name and lets the proxy resolve it. When the tracker's name only resolves on the other side of the proxy (for example a tracker reachable only inside a VPN), use SOCKS5 or HTTP.

## Delete a proxy

A proxy that an integration uses cannot be deleted: the message lists those integrations. Pick another proxy, or **No proxy**, in them first.

## Troubleshooting

- **The sync fails with an unknown error after picking a proxy:** click **Test** on the proxy. A wrong password, a closed port or a proxy that cannot reach the internet shows up there.
- **The tracker's login page loads but the stats do not:** check that the proxy keeps the same exit IP between requests; some trackers tie a session to it.
