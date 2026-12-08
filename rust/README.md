# Starter Helpdesk (Rust)

A starter connector, written in Rust, for a helpdesk API: search and read help articles, and close
tickets.

<!-- generated below: do not edit -->

<a id="starter_helpdesk_rust"></a>

## Reference

A starter connector written in Rust for a helpdesk API: search and read help articles, and close tickets.

Key `starter_helpdesk_rust`, wasm module, version 0.1.0, published by Example Org. Capabilities: test.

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
| `close_ticket` (Close a ticket) | changes | Closes a ticket, with a note on how it was solved. |
| `get_article` (Read a help article) | reads | Reads one help article, with its text. |
| `search_articles` (Search help articles) | reads | Finds help articles by words, best first. |

**Privacy defaults** on this connector's connections

- personal: `assignee_email`, `requester_email`
- identifier: `article_id`, `id`
- text: `article_text`, `article_title`, `note`, `subject`
- `assignee_email` hides behind a `email` placeholder
- `requester_email` hides behind a `email` placeholder
- holds text people outside an AI session can write

## Tested with

- Example Helpdesk API REST v1, with fixtures, not live

The compatibility report of each release lists the results with their dates.
