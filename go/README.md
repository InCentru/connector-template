# Starter Helpdesk (Go)

A starter connector, written in Go, for a helpdesk API: list, read and open tickets.

<!-- generated below: do not edit -->

<a id="starter_helpdesk_go"></a>

## Reference

A starter connector written in Go for a helpdesk API: list, read and open tickets.

Key `starter_helpdesk_go`, wasm module, version 0.1.0, published by Example Org. Capabilities: test.

**Setup**

1. Create an API key in the helpdesk for incentru to use.

**Connection fields**

| Field | Type | | What it is |
|---|---|---|---|
| `base_url` (Helpdesk address) | url | required | The address of the helpdesk API. |
| `api_key` (API key) | string | required, secret | An API key of the helpdesk, sent in X-API-Key. |

**Actions**

| Action | | What it does |
|---|---|---|
| `create_ticket` (Open a ticket) | changes | Opens a ticket for a person. |
| `get_ticket` (Get a ticket) | reads | Reads one ticket by its number. |
| `list_tickets` (List tickets) | reads | Lists tickets, optionally those in a status or raised by one person. |

**Privacy defaults** on this connector's connections

- personal: `assignee_email`, `requester_email`
- identifier: `id`
- text: `note`, `subject`
- `assignee_email` hides behind a `email` placeholder
- `requester_email` hides behind a `email` placeholder
- holds text people outside an AI session can write

## Tested with

- Example Helpdesk API REST v1, with fixtures, not live

The compatibility report of each release lists the results with their dates.
