> AI:W

# witch-moon-rpg

A 2D grid-based RPG, based on Moonring with a Slavic witchcraft theme. The main audience is the user, so being close to Moonring is fine. The next step is the combat prototype in [gen-docs/Prototype.md](gen-docs/Prototype.md).

## Directories

| Directory | Tier | Role |
|-----------|------|------|
| `prompts/` | `AI:R` | Written by the user. Source of truth for intent. Claude reads these and never edits them. |
| `gen-docs/` | `AI:W` | Written by Claude, reviewed and corrected by the user. |

## Generation Tiers

Documents use the [0rwx](https://0rwx.com) labels, modeled on Unix permissions. A label records how much AI was involved in a document. What matters is how far the user can still check the work, not which tool was used. Each document declares its tier in a blockquote on its first line, for example `> AI:R`.

| Tier | 0rwx name | Meaning for Claude |
|------|-----------|--------------------|
| `AI:0` | Hand made | Do not read, quote, summarize, or edit it. |
| `AI:R` | AI inspired | Read only. The user writes every word. Never edit, reformat, fix typos in, or move it. |
| `AI:W` | AI collaboration | Read and write. The user reads and fixes everything Claude writes here. |
| `AI:X` | AI made | Claude owns the content. The user curates it rather than reviewing it line by line. |

- **No marker means `AI:R`.** Ask before writing to an unmarked file. Repo meta files (`README.md`) are unmarked; edit them only when asked.
- **`AI:W` content must stay easy to check.** It is only `AI:W` while the user can follow it, so keep it short, put assumptions in plain view, and make small edits rather than rewrites. Volume that can't be checked belongs in `AI:X`.
- Never add, change, or remove a tier marker. Only the user changes tiers.
- New documents Claude creates start with `> AI:W`.
- `AI:R` documents are the source of truth for the user's intent. When an `AI:W` document contradicts one, the `AI:R` document wins: update the `AI:W` document or flag the conflict, never the reverse.
- Each idea's hand-written brief from the user is either a `Prompt.md` file or a `prompts/` directory (`AI:R`, including every file in `prompts/`). Derived documents (`Overview.md`, mechanics docs, etc.) are `AI:W`.
- In `AI:W` documents, keep Claude's own proposals distinct from the user's stated ideas (e.g. under an "Open Questions" or "Proposals" heading) so the user can see what they did not write.

## Code

- The engine is Godot.
- New code files are `AI:W`: the user reviews all of it. Keep changes small enough to review.
- Mark each script on its first line with a comment, for example `# AI:W` in GDScript.
- Files that Godot writes itself, such as scenes and `project.godot`, are also `AI:W` but carry no marker, since Godot may remove it when saving.

## Working Rules

- New documents from Claude go in `gen-docs/` and start with `> AI:W`.
- `gen-docs/` may repeat content from `prompts/`. That duplication is intentional.
- If the two disagree, `prompts/` wins, unless the user has said otherwise more recently. Update the `gen-docs/` file or flag the conflict.
- Keep Claude's additions under a "Proposals" or "Open Questions" heading until the user accepts them.
