> AI:W

# Combat Prototype

## Goal

Find out whether turn-based combat built on telegraphed AOEs is fun, using as little content as possible.

The prototype should answer:

1. Is reading and dodging telegraphs interesting turn after turn?
2. Does edge dodging create real choices, or is it automatic?
3. Do Flame and Ward play differently?
4. Do telegraphs still matter once Raven's mobility is added?

## Scope

**Included:** one combat grid, turn-based combat, a few enemies, Flame and Ward, then Raven.

**Excluded:** overworld, zoom-in maps, procedural generation, dialog, progression, loot, and the other three covens. Placeholder art is enough.

## What We Need

### Grid

- One hand-made arena that fits on a single screen
- Walls that block movement
- Clear highlighting for telegraphed cells

### Player

- Move, basic attack, use a spell, or wait
- Health, mana shield, and energy
- The shield takes damage before health and doesn't regenerate during a fight

### Enemies

The proposed set covers three different dodging problems:

| Enemy | Telegraph | What it tests |
|-------|-----------|---------------|
| Brute | Small area next to it | Close-range dodging |
| Archer | Long line | Moving sideways and using walls |
| Caster | Large area at range | Edge dodging and planning ahead |

### Covens

Spells are TBD. Each coven needs only enough to show its style:

- **Flame:** a single-target attack and an AOE. Gains energy from direct damage.
- **Ward:** a shield ability and a ground zone. Gains energy from absorbing AOE edges.
- **Raven (second phase):** a teleport and one form. Gains energy from changing form to escape an AOE.

## Proposed Rules

Suggested by Claude as a starting point for testing:

**Turn order**

1. The player takes one action.
2. Attacks telegraphed on the previous turn land.
3. Enemies without a pending attack move or telegraph a new one.

**Edge dodge**

- You must start your action inside the telegraphed area and end it one cell outside.
- Diagonal cells count as adjacent.
- Each attack pays out once.

**Ward's edge absorption**

- Ward can stand on an AOE's outermost cells and take the hit on the shield to gain energy.
- This should pay more than an edge dodge, because it costs shield.

**Large AOEs** need more than one turn of warning if the player can't escape in a single move.

## Build Order

1. Grid, movement, turn order, and one enemy
2. Telegraphs, damage, health, and shield
3. Energy and edge dodging
4. The remaining enemies
5. Flame and Ward
6. Playtest and adjust
7. Raven, then playtest again

If dodging isn't interesting after step 4, fix it before adding covens.

## Success Criteria

- Players sometimes choose a worse position to earn an edge dodge.
- The same fight calls for different tactics as Flame and as Ward.
- Waiting or retreating isn't the best strategy.
- Deaths feel like the player's mistake.
- With Raven, telegraphs still affect where the player moves.

## Open Questions

- In narrow attacks, such as the Archer's line, every cell is an edge. Can Ward absorb them all?
- Do small melee attacks make edge dodging too easy?
- Do enemy attacks hurt other enemies?
- How much energy does the player start a fight with?
- Is it one action per turn, or a move plus an action?
