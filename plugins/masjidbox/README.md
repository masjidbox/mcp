# Masjidbox

Prayer times and masjid details from [Masjidbox](https://masjidbox.com), the
platform masjids use to publish their prayer times, jumu'ah times and donation
campaigns. Read-only, no account, no key.

This plugin connects two hosted MCP servers.

## `masjidbox`: masjids and prayer times

`https://mcp.masjidbox.com/public`

| Tool | What it does |
| --- | --- |
| `find_masjid` | finds up to 5 masjids by name and town, or near a point |
| `get_masjid` | a masjid's name, address, timezone, website and Masjidbox page |
| `get_prayer_times` | athan, iqamah (when the masjid sets it) and sunrise times for today, the next 7 days, this month or next month |
| `get_jumuah_times` | the jumu'ah services of the next Friday |
| `get_donation_campaign` | the donation campaign a masjid runs on Masjidbox, with the amount raised and the goal when published |

When a masjid has not supplied its own times, the answer says they are
calculated with its method.

Try: *"When is maghrib at the East London Mosque today?"*

## `masjidbox-docs`: the Masjidbox API docs

`https://mcp.masjidbox.com/docs`

| Tool | What it does |
| --- | --- |
| `search_docs` | searches the API guides, operations and error codes, in English or French |
| `fetch_doc` | reads a whole docs page |

Try: *"How do I verify a Masjidbox webhook signature?"*

## Limits

Requests are rate-limited per IP address; over the limit the servers answer
`429` with `Retry-After`.

## Links

- Documentation: https://hub.masjidbox.com/docs/mcp
- Privacy: https://masjidbox.com/privacy
- Terms: https://masjidbox.com/terms
- Support: https://support.masjidbox.com/

## License

MIT for the files of this plugin. The Masjidbox name and logo are not covered
by it. The data the servers return is covered by the
[terms](https://masjidbox.com/terms).
