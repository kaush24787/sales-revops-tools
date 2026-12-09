# Affiliate Link Sync SOP

## Rule

Whenever you update `affiliate_network/affiliates.json` and say **"sync affiliates"**, immediately replace all `TODO_INSERT_LINK` placeholders across every live HTML file on GitHub in one pass.

## Scope

- Applies to all live HTML files under `affiliate_network/hubs/*/` on the `main` branch of `kaush24787/sales-revops-tools`.
- Replace only `TODO_INSERT_LINK` occurrences; preserve `rel="sponsored noopener"` and all other attributes.
- Use the `affiliate_url` value from `affiliate_network/affiliates.json` for each program name matched in the HTML.
- Do not change any other content in the HTML files.

## Trigger

Person says: "sync affiliates" (or equivalent).

## Action

1. Read updated `affiliate_network/affiliates.json`.
2. Fetch all live tool HTML files from GitHub.
3. Replace each `TODO_INSERT_LINK` with the corresponding `affiliate_url`.
4. Commit and push all changed files to `main` in a single pass.
5. Confirm which files were updated and which placeholders remain (if any).