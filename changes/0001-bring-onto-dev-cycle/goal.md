# 0001 Bring Patuh onto the dev cycle
Outcome: changes to Patuh follow the same cycle as the rest of Miraz AI's projects: goal card, gates, PR record.
How we'll know: CI runs type check, 101 tests, web build, production advisories and a secret scan; the Claude Stop hook runs `npm run check`.
Non-negotiables: regulation texts in `library/` come from the official source and are never marked `verified: yes` without a note in `library/VERIFIED.md`; every user-facing text exists in English and Indonesian; no behaviour changes in this change.
Context: standard is docs/DEVELOPMENT.md, adapted from miraz-io/helio. Patuh already had CI for check and build; this adds the audit and secret scan, the hook, and the context files. The repo is public and Apache-2.0, so keep internal notes out of it.
