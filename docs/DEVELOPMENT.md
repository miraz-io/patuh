# How Patuh changes

Same cycle as Miraz AI's other projects (adapted from `docs/DEVELOPMENT.md` in miraz-io/helio).

- **Hard gates** are enforced by CI and the Claude Stop hook. They are the only rules.
- **Everything in markdown is context** (goal cards, `CLAUDE.md`, `CONTRIBUTING.md`). Claude may question it or change approach, and says why in the PR when it departs from the goal card.

## The loop
Ask → Goal card (`changes/<id>/goal.md`: outcome, how we'll know, 0-3 non-negotiables) → Mock (only if people will see or touch it; the owner approves) → Build and prove (the "how we'll know" becomes tests) → Record (the PR says what was built, decided, and where it differs from the goal card) → Ship (the owner approves releases).

## Hard gates
| # | Gate | Enforced by |
|---|------|-------------|
| 1 | Type check (`npm run check`) | CI, Stop hook |
| 2 | Tests (`npm run check`) | CI, Stop hook |
| 1 | Web build (`npm run build`) | CI |
| 5 | Production advisories (`npm audit --omit=dev`) and secret scan | CI |
