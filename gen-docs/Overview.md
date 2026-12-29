> AI:W

# Overview

## Pitch

A single-player, old-school 90s-style RPG in pixel art, played on a 2D grid. You are a witch in an open world, growing in power by learning techniques from different covens. The world mixes hand-crafted maps with procedural dungeons.

In short: Moonring with a witchcraft theme.

## Inspirations

- **Moonring (2023):** the main model for structure and systems.
- **Black Book:** witches as "Knowers" within village life.
- **Slavic folklore:** figures such as Baba Yaga.
- **Bayonetta:** Witch Time, the inspiration for edge dodging.
- **Old-school roguelikes and dungeon crawlers.**

## Theme: Knowers

Witches are Knowers. Townsfolk don't hate them. They recognize a Knower's power, take care not to upset one, and sometimes come asking for help.

Most attacks and abilities are magic, learned from the covens in [Covens.md](Covens.md). You choose a primary and a secondary coven and combine their abilities into your own kit.

## World

- **Overworld:** a hand-crafted, zoomed-out map. Each cell is a type of terrain, such as forest, hills, or mountains.
- **Zoom-in maps:** entering an overworld cell generates a small local map of that terrain.
- **Dungeons:** named dungeons generate a new layout, themed to that dungeon, on each visit. Floors can have side objectives, such as beating a miniboss for the key to the next level.

## Combat

Combat is turn-based and built around areas of effect (AOEs). Actions take different amounts of time, measured in ticks, so quick actions let you act more often than slow ones.

- **Telegraphs:** most enemies show where an attack will land, giving you a chance to move away.
- **Edge dodging:** ending up one cell outside an attack generates energy, as your wards absorb part of it. Every coven can do this, and Ward gains extra benefits from it.
- **Mana shield:** absorbs damage before health does and regenerates outside combat. Health is expensive to restore.
- **Energy:** powers active abilities. Each coven has its own way to generate it.

[Prototype.md](Prototype.md) covers the first test of these rules.

## Progression and Dialog

Both follow Moonring:

- **Progression:** you advance by completing challenges, not by grinding experience.
- **Dialog:** NPCs suggest topics, and you can also type your own. Some quests depend on asking about something the NPC didn't mention.

## Proposals

Suggested by Claude, not yet accepted:

- Give each coven a use in village life, so the Knower theme affects more than combat.
- Rename the mana shield or energy, since "mana" could mean either.
- Drain energy outside combat, so it can't be farmed from weak enemies and saved up.
- Give fights a purpose beyond money, such as guarding an objective, and put a cost on retreating to regenerate the shield.
- Offer more challenges than the player needs to advance, so one hard challenge isn't a wall.
- Keep a journal of dialog clues, and accept synonyms for typed topics.
- If scope needs cutting, cut the zoom-in maps first.

## Open Questions

- Do covens worship different gods, or follow their own manuals and disciplines?
- What happens when you die?
- What reason does the player have to enter an ordinary overworld cell?
- Does Moonring's moon cycle carry over?
