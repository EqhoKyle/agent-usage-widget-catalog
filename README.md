# agent-usage-widget catalog

Canonical catalog of AI provider pricing, model quality, and subscriptions consumed by [agent-usage-widget](https://github.com/EqhoKyle/agent-usage-widget).

The widget fetches `catalog.json` from this repo's main branch every 24 hours, caches it locally, and falls back to the version embedded in the binary if fetch fails.

## Updating

Use Claude Code or any agent — see [`UPDATE.md`](./UPDATE.md) for the agent prompt and source-of-truth URLs for each provider.

Manual edits also fine. Just bump `last_updated`, validate JSON, push to `main`.

## Schema

Top-level: `{ last_updated, subscriptions[], models[] }`. See `Catalog` struct in the widget repo for the exact Rust types serde-serializes from.
