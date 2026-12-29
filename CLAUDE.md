> AI:W

# ultima-rpg

A 2D grid-based RPG, based on Moonring with a Slavic witchcraft theme. The main audience is the user, so being close to Moonring is fine. The repo-level [CLAUDE.md](../CLAUDE.md) defines the tiers and content rules.

## Directories

| Directory | Tier | Role |
|-----------|------|------|
| `prompts/` | `AI:R` | Written by the user. Source of truth for intent. Claude reads these and never edits them. |
| `gen-docs/` | `AI:W` | Written by Claude, reviewed and corrected by the user. |

## Code

This applies once the project has its own repo. No code goes in `game-ideas`.

- The engine is Godot.
- New code files are `AI:W`: the user reviews all of it. Keep changes small enough to review.
- Mark each script on its first line with a comment, for example `# AI:W` in GDScript.
- Files that Godot writes itself, such as scenes and `project.godot`, are also `AI:W` but carry no marker, since Godot may remove it when saving.

## Working Rules

- New documents from Claude go in `gen-docs/` and start with `> AI:W`.
- `gen-docs/` may repeat content from `prompts/`. That duplication is intentional.
- If the two disagree, `prompts/` wins, unless the user has said otherwise more recently. Update the `gen-docs/` file or flag the conflict.
- Keep Claude's additions under a "Proposals" or "Open Questions" heading until the user accepts them.
