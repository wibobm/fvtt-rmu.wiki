# Creature Law Macros and API

Everything on this page needs the **Creature Law** module. The command itself sits where
every other one does, on `game.system.api`, but what it reads is the module's: the biome
list and Chapter 15's encounter tables. With the module disabled it posts a warning and
does nothing.

For what the dialog itself does, see [[Scene Encounters]]. For everything that does
**not** depend on Creature Law, see [[APIs and Macros]].

---

## Contents

1. [Random encounters](#1-random-encounters)
2. [Quick reference](#2-quick-reference)

---

## 1. Random encounters

### rmuMacroRollEncounter(options)

Opens the **Random Encounter** dialog, makes the rolls, and posts the result to chat. It
is the same thing as the minotaur button in the scene controls, so it is worth a macro
only when you want to skip some of the questions.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/25260476-6278-44ad-9a31-af8347d3cba1" />


```js
game.system.api.rmuMacroRollEncounter();
```

Anything you already know about where the party is can be filled in for you. Everything
else is still asked, and everything here is still yours to change before you roll:

```js
game.system.api.rmuMacroRollEncounter({
  biome: 'Underground',   // or 'U' - the letter or the name, any case
  hasWater: true,
  terrain: 'forested',
  density: 'uninhabited'
});
```

| Option | What it sets |
| --- | --- |
| `biome` | Where they are. Give the letter (`'U'`) or the name (`'Underground'`), in any case, as your world shows the name. Only biomes the encounter tables cover will match. |
| `surroundingBiome` | The biome a Special biome is within - the forest around the ruin. See [the surroundings](#the-surroundings) below. |
| `hasWater` | Whether there is water in this stretch of it - a river through the forest, a pool in the cave. |
| `hasLand` | Whether there is land off this stretch of coast. The Ocean is the only biome that asks. |
| `terrain` | The ground they are crossing. See [the terrain](#the-terrain) below. |
| `density` | How populated the land is. See [the population density](#the-population-density) below. |

### The biomes

These are the eighteen the encounter tables cover. Either column works for `biome` - the
letter or the name, in any case - and the name is matched as your world shows it, so a
translated name works too. The six marked Special sit within another biome, and ask
for `surroundingBiome` as well.

| Biome | Code | |
| --- | --- | --- |
| Alpine | `A` |  |
| Boreal Forests | `B` |  |
| City / Civilization | `C` | Special |
| Hot Deserts | `D` |  |
| Enchanted / Essænce / ExtraPlanar | `E` | Special |
| Temperate Forest | `F` |  |
| Grange / Farmland / Grazelands | `G` | Special |
| Haunted / Burial / Battleground | `H` | Special |
| Ice Caps & Polar Desert | `I` |  |
| Jungle / Tropical Forest | `J` |  |
| Ocean | `O` |  |
| Prairies & Steppes | `P` |  |
| Ruins | `R` | Special |
| Savanna / Grassland | `S` |  |
| Tundra | `T` |  |
| Underground | `U` |  |
| Volcanic | `V` | Special |
| Deserts & Xeric Scrublands | `X` |  |

The codes are the book's own - the same letters the creature entries use to say where a
creature is found, and the same ones the encounter tables are titled with.

Name a biome the tables do not cover and you get a notification and the ordinary picker -
it never rolls somewhere else quietly. `hasWater` and `hasLand` are read only where that
biome's tables actually distinguish them; elsewhere they are ignored, because the book
asks no such question there.

A biome given here is used for this roll only. It does not become the biome the dialog
opens on next time.

A good use for it is a scene button: one macro per region of the map, each naming its own
biome and terrain, so a roll on the road is two clicks rather than six answers.

### The surroundings

Six of them the book marks Special - City, Enchanted, Grazelands, Haunted, Ruins and
Volcanic - and their tables send part of the roll out to the biome around them. A ruin on
a moor is not a ruin in a jungle, and what you meet there differs. The dialog asks which
only when the biome is one of those six.

Name it and the question is answered before it is put:

```js
game.system.api.rmuMacroRollEncounter({
  biome: 'Ruins',
  surroundingBiome: 'Boreal Forests'
});
```

It takes a letter or a name, the same as `biome`. A Special biome cannot be within
another - there is no answering Ruins with Ruins - so one given there is dropped without
comment. Given for a biome that asks nothing it is simply held, and is there should you
change the biome to one of the six before you roll.

### The terrain

How easily the party is spotted on the ground they are crossing. Either column works, and
the modifier is what picking it adds to the GM's Activity Roll - a higher roll means they
are more likely to be noticed, so open ground counts against them and jungle for them.

| Terrain | Name | |
| --- | --- | --- |
| `flat-open` | Flat and open | +50 |
| `rough-hilly` | Rough or hilly | +10 |
| `mountain` | Mountain | +0 |
| `scrubland` | Scrubland | -10 |
| `swamp-marsh` | Swamp or marsh | -10 |
| `forested` | Forested | -25 |
| `jungle` | Jungle | -50 |

### The population density

How populated the land is. This one adds nothing to either roll - it is the column the
result is read down, and it decides how much of what you meet is people rather than
creatures. Where it is dense you meet the locals long before anything with teeth;
in a waste it is the other way about.

| Density | Name |
| --- | --- |
| `dense` | Dense |
| `moderate` | Moderate |
| `light` | Light |
| `uninhabited` | Uninhabited |
| `waste` | Waste |

### What the dialog does

Two open-ended d100s. The party's **Avoidance Roll** is modified for how well they pass
unnoticed - their number, their pace, their stealth, the hour they travel. The GM's
**Activity Roll** is modified for how much is abroad to notice them - the region's
population, its terrain, the weather, any pursuit.

The difference decides it. Below 1 no encounter, and if something was chasing them the
trail is lost. Anything higher is looked up against the local population density, which
says who was met - the region's **inhabitants** or its **creatures** - and on what terms,
from sighted at a distance through to walking into an ambush. Where something was
met, the biome's own tables are rolled to say what it was, and the card links the creature
so you can drag it onto the scene.

Two fields fill themselves in from the scene when the dialog opens. **Party size** counts
the tokens your players own or can see. **Tracking / Stealth** works out the book's "best
skill value plus the ranks of the others" from their sheets - hover the information icon
beside it to see who contributed what. Both are only a starting point; type over either.

### If you are a player, you may be asked to roll

The GM can set **Rolled by** to your name instead of rolling it themselves. A card appears
in your chat asking for the party's avoidance roll; press **Roll Avoidance** and your dice
land on the table. The GM's side of it follows automatically and the result is posted.

The card stays in the log afterwards with its button spent, so it remains a record of who
was asked and when.

### What players see of the result

With [[Meta-Gaming Reduction]] off, the encounter card is public and complete - everyone
reads every figure.

With it on, the card is still public, but everything the roll *found* is held back for the
GM: the Activity Roll, the difference, and the whole encounter block, which tells players
only that the GM will narrate the result. The GM's copy carries a key on the card, as the
other redacted cards do, and unlocking it hands the full card to the table - for when the
party finds out the hard way.

The avoidance roll is the exception, being the party's own stealth rather than the GM's
secret:

| Meta-Gaming Reduction | Who reads the avoidance roll |
| --- | --- |
| None | Everyone, along with the rest of the card |
| Foes | Everyone, when a player rolled it |
| Foes + Players | The GM, and the player who threw it |
| Max | The GM alone |

A roll the GM made on the party's behalf is the GM's own, and stays with them at every
level other than None. The 3D dice follow the card exactly: a face for whoever may read
the number, a featureless ghost for everyone else.

---

## 2. Quick reference

| Call | Purpose |
| --- | --- |
| `game.system.api.rmuMacroRollEncounter(opts)` | Roll a random encounter |

**"Random encounters need the Creature Law module"** - the module is disabled, or has not
finished handing the system its tables. Enable it and reload.

**The encounter dialog offers only some biomes** - only biomes the encounter pack can
actually roll are listed. That is the pack's coverage, not a setting.
