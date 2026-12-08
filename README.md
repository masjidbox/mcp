<p align="center"><img src="masjidbox.png" width="96" height="96" alt="Masjidbox"></p>

# Masjidbox MCP servers

Hosted [Model Context Protocol](https://modelcontextprotocol.io) servers for
[Masjidbox](https://masjidbox.com), the platform masjids use to publish their
prayer times, jumu'ah times, content and donation campaigns.

There is nothing to install: each server is a URL you add to your assistant.
This repository holds no server code; it documents the endpoints.

| Server | URL | For | Sign-in |
| --- | --- | --- | --- |
| Public | `https://mcp.masjidbox.com/public` | anyone: find a masjid, read its times | none |
| Masjid managers | `https://mcp.masjidbox.com/masjid` | the managers of a masjid: read and change it | OAuth 2.1, Masjidbox dashboard account |
| Docs | `https://mcp.masjidbox.com/docs` | developers: search the API docs | none |

Transport: Streamable HTTP. Listed on the
[official MCP Registry](https://registry.modelcontextprotocol.io) as
`com.masjidbox/masjids` and `com.masjidbox/masjid-managers`.

## Public server

Read-only, no account, no key.

| Tool | What it does |
| --- | --- |
| `find_masjid` | finds up to 5 masjids by name and town, or near a point |
| `get_masjid` | a masjid's name, address, timezone, website and Masjidbox page |
| `get_prayer_times` | athan, iqamah (when the masjid sets it) and sunrise times for today, the next 7 days, this month or next month |
| `get_jumuah_times` | the jumu'ah services of the next Friday |
| `get_donation_campaign` | the donation campaign a masjid runs on Masjidbox, with the amount raised and the goal when published |

When a masjid has not supplied its own times, the answer says they are
calculated. Requests are rate-limited per IP address; over the limit the server
answers `429` with `Retry-After`.

Try it: *"When is maghrib at the East London Mosque today?"*,
*"What time is jumu'ah this Friday at a masjid near Lyon Part-Dieu?"*

## Add it to your assistant

**Claude** (claude.ai, Desktop, mobile): Settings → Connectors → Add custom
connector, then paste the URL.

**Claude Code**

```sh
claude mcp add --transport http masjidbox https://mcp.masjidbox.com/public
```

**Claude Code plugin**

`plugins/masjidbox` packages the public server and the docs server as a Claude
Code plugin. To use them before it is listed, add the servers directly:

```sh
claude mcp add --transport http masjidbox https://mcp.masjidbox.com/public
claude mcp add --transport http masjidbox-docs https://mcp.masjidbox.com/docs
```

**Cursor, VS Code and other clients** (`mcp.json`)

```json
{
  "mcpServers": {
    "masjidbox": {
      "type": "http",
      "url": "https://mcp.masjidbox.com/public"
    }
  }
}
```

For the managers server, use `https://mcp.masjidbox.com/masjid`: the client
opens the Masjidbox dashboard, where a manager chooses what the assistant may
read or change, for 7 or 14 days. See
[Connect an AI assistant](https://hub.masjidbox.com/docs/mcp) and
[Using assistants safely](https://hub.masjidbox.com/docs/mcp/security).

## Links

- Documentation: https://hub.masjidbox.com/docs/mcp
- Privacy: https://masjidbox.com/privacy
- Terms: https://masjidbox.com/terms
- Support: support@masjidbox.com

## License

The files in this repository are under the [MIT License](LICENSE). The
Masjidbox name and logo are not covered by it. The data the servers return is
covered by the [terms](https://masjidbox.com/terms).
