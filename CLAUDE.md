> AI:W

# ultima-rpg

A 2D grid-based RPG, based on Moonring with a Slavic witchcraft theme. The main audience is the user, so being close to Moonring is fine. The repo-level [CLAUDE.md](../CLAUDE.md) defines the tiers and content rules.

## Directories

| Directory | Tier | Role |
|-----------|------|------|
| `prompts/` | `AI:R` | Written by the user. Source of truth for intent. Claude reads these and never edits them. |
| `gen-docs/` | `AI:W` | Written by Claude, reviewed and corrected by the user. |

## Working Rules

- New documents from Claude go in `gen-docs/` and start with `> AI:W`.
- `gen-docs/` may repeat content from `prompts/`. That duplication is intentional.
- If the two disagree, `prompts/` wins, unless the user has said otherwise more recently. Update the `gen-docs/` file or flag the conflict.
- Keep Claude's additions under a "Proposals" or "Open Questions" heading until the user accepts them.
