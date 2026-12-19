# Patuh

Open-source AI and data-protection compliance workspace for Indonesia (UU PDP, aligned with GDPR). Node 24+, Hono, SQLite (`node:sqlite`), React UI in `web/`. `README.md` has the overview, `CONTRIBUTING.md` the contributor rules.

## Commands
- Gates (also run by the Stop hook and CI): `npm run check` (types and tests), `npm run build`. CI adds `npm audit --omit=dev` and a secret scan.
- Run locally: `npm run build && npm run admin -- init && npm start`.

## How work flows
See `docs/DEVELOPMENT.md`. Each change has a short `changes/<id>/goal.md`: it is context, not a checklist. Find the best way to the outcome; if you depart from the goal card or think it is wrong, say why in the PR. The gates are the only hard rules.

## Gotchas
- This repo is public (Apache-2.0): no internal notes, client names or secrets in commits, issues or PRs.
- Regulation texts in `library/` are copied from the official source; never mark `verified: yes` without recording the check in `library/VERIFIED.md`. ISO texts get our own short labels only.
- Every text shown to people exists in English and Indonesian (`web/i18n.ts`); code and comments are in English.
- No new dependency for something a few lines can do.
