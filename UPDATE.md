# Agent Update Instructions

Read this file when asked to refresh `catalog.json`. You are updating pricing, quality scores, and the model lineup for the agent-usage-widget.

## Process

1. **Read the current `catalog.json`** to understand the current state and schema.
2. **For each provider**, verify or update:
   - `input_per_m_usd`, `output_per_m_usd`, `cache_read_ratio`
   - `swe_bench_verified` (if a newer benchmark result exists)
   - `tok_per_sec_typical` (if measurably changed)
   - `promo_expires` (clear if expired; add for new promos)
   - `note` (free-form caveats)
3. **Add new flagship models** if a provider released one since `last_updated`.
4. **Remove deprecated models** only if the provider has shut down the endpoint.
5. **Bump `last_updated`** to today's date.
6. **Commit + push** with a one-line summary of what changed.

## Source-of-truth URLs (verified May 2026; confirm still live)

| Provider | Pricing | Models / changelog |
|---|---|---|
| Anthropic | https://platform.claude.com/docs/en/about-claude/pricing | https://docs.claude.com/en/release-notes |
| OpenAI | https://developers.openai.com/api/docs/pricing | https://platform.openai.com/docs/models |
| Google Gemini | https://ai.google.dev/gemini-api/docs/pricing | https://ai.google.dev/gemini-api/docs/models |
| DeepSeek | https://api-docs.deepseek.com/quick_start/pricing | https://api-docs.deepseek.com/news |
| Moonshot Kimi | https://platform.moonshot.ai/pricing | — |
| Alibaba Qwen | https://www.alibabacloud.com/help/en/model-studio/billing-for-model-studio | https://qwen.ai |
| Zhipu GLM | https://z.ai/pricing | https://z.ai |
| Cerebras | https://www.cerebras.ai/pricing | https://www.cerebras.ai/blog |

## Benchmark sources (for `swe_bench_verified`)

- SWE-Bench Verified: https://www.swebench.com/
- LiveCodeBench: https://livecodebench.github.io/
- Artificial Analysis: https://artificialanalysis.ai/
- Provider-published numbers in their model release blog posts (treat with skepticism)

When a model has no SWE-Bench Verified score, estimate from related benchmarks and add a `"note": "swe estimated from X"` field. Do **not** invent numbers.

## Schema rules

- `id` is stable; never rename. If a model rebrands, deprecate (delete) the old `id` and add a new entry.
- `subscription_id` must reference an existing entry in `subscriptions[]`, or be `null` for pay-per-use only.
- `task_types` is an array of: `"research"`, `"scope"`, `"build"`, `"debug"`, `"review"`.
- All `_per_m_usd` values are USD per 1,000,000 tokens.
- `cache_read_ratio` is the cached-input cost as a fraction of normal input cost (e.g. `0.1` = 10%).
- `promo_expires` is ISO date `YYYY-MM-DD`.

## After committing

The widget polls every 24 hours. To force a refresh, the user clicks the ↻ button next to the catalog age in advisor view. No deploy step needed — GitHub serves `catalog.json` directly via raw URL.
