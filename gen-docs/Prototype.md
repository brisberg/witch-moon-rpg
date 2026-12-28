> AI:W

# Combat Prototype

## Goal

Find out whether turn-based combat built on telegraphed AOEs is fun, using as little content as possible.

The prototype should answer:

1. Is reading and dodging telegraphs interesting turn after turn?
2. Does edge dodging create real choices, or is it automatic?
3. Do Flame and Ward play differently?
4. Do telegraphs still matter once Raven's mobility is added?
5. Do different action speeds add interesting choices?

## Scope

**Included:** one combat grid, turn-based combat, a few enemies, Flame and Ward, then Raven.

**Excluded:** overworld, zoom-in maps, procedural generation, dialog, progression, loot, and the other three covens. Placeholder art is enough.

## What We Need

### Grid

- One hand-made arena that fits on a single screen
- Walls that block movement
- Clear highlighting for telegraphed cells, with tick countdowns

### Player

- Move, basic attack, use a spell, or wait
- Health, mana shield, and energy
- The shield takes damage before health and doesn't regenerate during a fight

### Enemies

Three enemies, each posing a different dodging problem:

| Enemy | Telegraph | What it tests |
|-------|-----------|---------------|
| Brute | Small area next to it | Close-range dodging |
| Archer | Long line | Moving sideways and using walls |
| Caster | Large area at range | Edge dodging and planning ahead |

### Covens

Spells are TBD. Each coven needs only enough to show its style:

- **Flame:** a single-target attack and an AOE. Gains energy from direct damage.
- **Ward:** a shield ability and a ground zone. Gains extra benefits from edge dodging.
- **Raven (second phase):** a teleport and one form. Gains energy from changing form to escape an AOE.

## Turn Order

Combat uses a coarse tick system, based on Moonring's but with small numbers.

- Every action costs ticks: **quick = 1, normal = 2, heavy = 3**.
- When the player acts, the world runs tick by tick until the player can act again.
- Enemies use the same system, so a fast enemy may act several times during one slow player action, and the reverse.
- Every telegraph shows how many ticks remain until it lands.
- Before the player commits to an action, the game marks every telegraphed attack that will land before they can act again.
- An action takes effect on its last tick. If a move finishes on the same tick an attack lands, the move happens first and the player escapes.

Starting costs, to be tuned:

| Action | Ticks |
|--------|-------|
| Move one cell | 1 |
| Wait | 1 |
| Basic attack | 2 |
| Spells | 1 to 3, set per spell |

Setting every cost to 1 gives something close to flat turns, for comparison.

## Proposed Rules

Suggested by Claude as a starting point for testing:

**Edge dodge**

- Every coven gains energy by standing one cell outside an attack when it lands.
- Diagonal cells count as adjacent.
- Each attack pays out once.

**Telegraph warning:** an attack must give at least as many ticks of warning as it takes to walk out of its area, plus the longest action the player could already be committed to.

## Build Order

1. Grid, movement, tick system, and one enemy
2. Telegraphs with countdowns, action preview, damage, health, and shield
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

- **How does Ward benefit from AOE edges?**
  - *Same dodge, bigger reward (current leaning):* Ward edge dodges like everyone else but gets more from it.
  - *Absorb the hit:* Ward stands on the AOE's outermost cells and takes the hit on the shield. In a one-cell-wide attack, every cell is an edge, so Ward could absorb all of it.
- **Should edge dodging require a "just dodge"?** You would have to be inside the area when you start your last action before the attack lands, and on its edge when it does. This is closer to Witch Time and stops the player earning energy by standing still. Is it fun and intuitive?
- Do small melee attacks make edge dodging too easy?
- Do enemy attacks hurt other enemies?
- How much energy does the player start a fight with?
- Can players follow the tick countdowns at a glance, or does combat become arithmetic?
