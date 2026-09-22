# How to Use the RMU Macro API

RMU ships a bag of ready-made commands you can put on buttons. They all live in one
place:

```js
game.system.api
```

Type any of them into a Foundry **Script macro** or the browser console (F12). There is
nothing to install and nothing to import - if you can copy a line and change a name in
quotes, you can use all of this.

```js
// A button that rolls Perception for whichever token you have selected
game.system.api.rmuMacroSkillAction('controlled', 'Perception');
```

---

## Contents

1. [The fastest way to make a macro](#1-the-fastest-way-to-make-a-macro)
2. [Two things to know first](#2-two-things-to-know-first)
3. [Attacks](#3-attacks)
4. [Spells](#4-spells)
5. [Skills and maneuvers](#5-skills-and-maneuvers)
6. [Defense: dodge, block, other DB, dodge skill, movement](#6-defense-dodge-block-other-db-dodge-skill-movement)
7. [Hit points and power points](#7-hit-points-and-power-points)
8. [Mounts](#8-mounts)
9. [GM tools: traps, falls, criticals, and random encounters](#9-gm-tools-traps-falls-criticals-and-random-encounters)
10. [Bonuses, penalties, and Action Points](#10-bonuses-penalties-and-action-points)
11. [Advanced: HUD and module development](#11-advanced-hud-and-module-development)
12. [Quick reference](#12-quick-reference)
13. [Troubleshooting](#13-troubleshooting)

Sections 3 to 10 are everything a player or GM needs for hotbar macros. Section 11 is for
people building a custom HUD, a module, or a sheet of their own.

---

## 1. The fastest way to make a macro

You do not have to write any code. Do this:

1. Open your character sheet.
2. **Drag a spell, skill, or attack onto the hotbar** at the bottom of the screen.
3. Click the new button. It rolls.

RMU wrote a little script for you. Right-click the button and choose **Edit Macro** to
see it - it is a working example of everything on this page, and you can change any
name in quotes to make it do something else.

Write a macro by hand only when you want something the sheet cannot express: a trap
that hits whoever is targeted, a potion that grants Action Points, a one-click "full
dodge" button.

---

## 2. Two things to know first

### 2.1 Token intent - saying *who* the macro acts on

Every command's first slot answers one question: **who is doing this?** You never have
to look a token up yourself - you just say which one you mean:

| Value | Meaning |
| --- | --- |
| `'controlled'` | The token you currently have selected on the scene. Exactly one must be selected. |
| `'current'` | Prefer the selected token; if nothing is selected, fall back to the token of your assigned character. For a GM this behaves like `'controlled'`. |
| `'target'` | The token you have **targeted** (right-click targeting). Exactly one must be targeted. |
| `'a1B2c3...'` | A specific token id, as a string. Handy for a fixed scene prop. |
| a token object | An actual `Token` or `TokenDocument`, if you already have one in a variable. |
| anything else | Same as `'controlled'`. |

`'current'` is the friendliest choice for a player's personal macro - it works whether or
not they remembered to click their token. `'controlled'` is the safest for a GM macro.

```js
game.system.api.rmuMacroSkillAction('current', 'Climbing');    // player-friendly
game.system.api.rmuMacroSkillAction('controlled', 'Climbing'); // must select a token
```

If the intent cannot be resolved (nothing selected, two things targeted, unknown id) the
macro posts a warning notification and stops. It never guesses.

### 2.2 Permissions and awaiting

You may only act on a token you own. If you do not, the macro warns and does nothing.

Nearly every function is **async**. In a Foundry Script macro you can use `await`
directly, and you should whenever you want to do something with the result:

```js
const result = await game.system.api.rmuMacroSkillAction('current', 'Perception');
console.log(result);
```

If you do not care about the result, calling without `await` is fine.

---

## 3. Attacks

### rmuMacroAttackAction(tokenIntent, attackName, specialization, chart, handed, options)

Rolls one of the attacker's own attacks against the targeted token, opening the usual
attack dialog. `attackName` may be the attack's **name** or its **item id**.

```js
game.system.api.rmuMacroAttackAction(
  'current',        // who attacks
  'Lucky Sword',   // attack name (or item id)
  '',               // specialization, '' when there is none
  'Arming Sword',   // attack chart name
  '1H'              // '1H', '2H', or '' when handedness does not apply
);
```

All four descriptors must match the attack as the sheet lists it - that is how the system
tells a one-handed sword swing apart from the two-handed one. 

Area-of-effect attacks skip the attack dialog and post a template-placement card instead.

---

## 4. Spells

### rmuMacroCastSpellAction(tokenIntent, spellListName, spellName, options)

Makes a spell casting roll (SCR). Both names are matched against the spell list and spell
as shown on the sheet, translated names included.

```js
// Cast Shock Bolt from the Fire Law list, using the selected token
game.system.api.rmuMacroCastSpellAction('current', 'Fire Law', 'Shock Bolt');

// An innate spell of the same name
game.system.api.rmuMacroCastSpellAction('current', 'Fire Law', 'Shock Bolt', { innate: true });
```

Options:

- `innate: true` - match only innate spells (they draw on the innate power pool).

Before the roll happens the system checks that the caster has the power points and, for a
(C) concentration spell, a free concentration slot. If either is missing you get a warning
and no roll. Any tokens you have **targeted** are carried into the casting dialog.

The *attack* half of a directed spell - the bolt itself - is rolled from the chat card the
cast produces. To trigger it from code, see
[rmuTokenSpellAttackAction](#rmutokenspellattackactiontokenintent-spell-options).

This macro searches only the spells the caster **knows** - an item's spells are cast
through `rmuMacroItemSCRAction` below, so a wand drawing from a list the caster
also knows never hijacks a macro written for their own copy.

---

### rmuMacroItemSCRAction(tokenIntent, itemIdOrName, spellName, options)

Casts a spell **from an item** - a wand, a staff, anything with a spell embedded in it.
Name the item, name the spell, and the item does the work: the roll is **Attunement**
(using a magic item is a skill of its own), the charge or daily use comes off the
**item**, and your own power points are untouched.

```js
// item: Wand of Sleep (kQ8xF2ab90CDmZfV)
game.system.api.rmuMacroItemSCRAction(null, "kQ8xF2ab90CDmZfV", "Sleep");
```

You do not have to type this either - **dragging an item's spell to the hotbar writes
it for you**, with the item's name in the comment above the call. The id is the
argument because it can never be ambiguous - two items can share a name, never an id.
Writing a macro by hand, the name works too: anything that matches no id is tried as
a name, and the warning tells you if it matched more than one item.

Options:

- `embedId` - picks the exact embedded-spell row when the item holds the same spell
  more than once (the warning tells you when you need it; a dragged macro fills it in
  for you).

Clicking an item spell on the Spells tab runs through this same call, so a macro can
never behave differently from the sheet.

---

## 5. Skills and maneuvers

### rmuMacroSkillAction(tokenIntent, skillName, specialization, options)

Rolls a skill as a maneuver: dialog, d100 open-ended roll, resolved result, chat card.
Returns the resolved maneuver result, or `null` if nothing was rolled.

```js
game.system.api.rmuMacroSkillAction('current', 'Perception');
game.system.api.rmuMacroSkillAction('current', 'Lore', 'Heraldry');
```

Useful `options`:

| Option | Effect |
| --- | --- |
| `prompt: false` | Skip the dialog entirely and roll with the default options. |
| `difficulty` | Preset the difficulty, e.g. `'Routine'`, `'Medium'`, `'Hard'`. |
| `otherBonus` | A number added to the roll. |
| `overrideSkillBonus` | Replace the actor's skill bonus outright. |
| `specialManeuver` | `'Endurance'` or `'Concentration'`. |
| `asLore: true` | Resolve on the Lore table with Lore defaults. |

```js
// A silent Perception check at Hard, no dialog
await game.system.api.rmuMacroSkillAction('current', 'Perception', '', {
  prompt: false,
  difficulty: 'Hard'
});
```

**Special maneuvers.** Endurance and Concentration are resolved from the actor's skill
groups the same way the Conditions tab does, so they work even at zero ranks. Name the
maneuver instead of a skill, or pass it as an option:

```js
game.system.api.rmuMacroSkillAction('current', 'Endurance');
game.system.api.rmuMacroSkillAction('current', '', '', { specialManeuver: 'Concentration' });
```

**Magical Ritual.** A ritual that comes up Partial Success, Failure or Absolute Failure
sends the caster to a spell failure table, and its chat card carries a **Roll Failure**
button. Three further options say which table that roll uses. Every other skill ignores
them, and the ritual's own roll dialog shows the same three fields, so a macro that sets
them is pre-filling that card:

| Option | Effect |
| --- | --- |
| `magicRitualRealm` | Realm whose spell failure table is used, e.g. `'Essence'`. Default: the caster's realm, or the first listed for a hybrid. |
| `magicRitualSpellType` | Which failure table of that realm: `'I'`, `'F'`, `'U'` or `'E'`. Default `'U'`. |
| `magicRitualTotalPowerPoints` | PP invested in the ritual. Added to the failure roll on an **Absolute Failure** only - the other two tiers roll unmodified. Default `0`. |
| `magicRitualMajorContributors` | Token ids of the ritual's major contributors, as an array of strings. Recorded on the card; nothing acts on it yet. Default `[]`. |

```js
// A ritual whose failure, if it comes, is rolled on Essence / Elemental with 24 PP at stake
await game.system.api.rmuMacroSkillAction('current', 'Magical Ritual', 'Elemental', {
  magicRitualRealm: 'Essence',
  magicRitualSpellType: 'E',
  magicRitualTotalPowerPoints: 24
});
```

Dragging Magical Ritual onto the hotbar writes a macro whose header already lists these
three, so you can fill them in without coming back here.

### rmuMacroRollParry(tokenIntent, options)

Rolls the Combat Training skill of the weapon the actor has elected to parry with.

```js
game.system.api.rmuMacroRollParry('current');
```

In active combat with a parry owed, this resolves **as** the parry maneuver and a full
success satisfies it. Outside that, it is an ordinary skill roll. If a parry is already
prepared, it tells you so and rolls nothing.

---

## 6. Defense: dodge, block, other DB, dodge skill, movement

Great candidates for one-click hotbar buttons.

```js
game.system.api.rmuTokenSetDodgeOption('current', 'full');     // none|passive|partial|full
game.system.api.rmuTokenSetBlockOption('current', 'partial');
game.system.api.rmuTokenSetOtherDB('current', 15);             // flat DB bonus
game.system.api.rmuTokenSetDodgeSkill('current', 'acrobatics'); // auto|running|acrobatics
game.system.api.rmuTokenSetActiveMovement('current', 'Swimming');
```

Dodge and block go through the same rules the sheet and combat tracker use: the shield
requirement for blocking, dodge/block coupling, and - in a live combat - turn, AP, and
concentration gating. They return `{ ok: boolean, reason?: string }` so a macro can react:

```js
const rs = await game.system.api.rmuTokenSetDodgeOption('current', 'full');
if (!rs?.ok) ui.notifications.warn(`Cannot dodge: ${rs?.reason}`);
```

`rmuTokenSetOtherDB` is a plain number on `system.defense.other` - no stance rules apply.

`rmuTokenSetDodgeSkill` picks which skill the dodge rolls against: `auto` follows the
movement mode, and a substitute is accepted only while the actor is trained in it. It also
takes the skill's own name (`'Acrobatics'`). `rmuTokenSetActiveMovement` takes a movement
mode as the Arms-tab select lists it, and switching modes drops a declared dodge skill that
no longer maps to the same one.

Both return a boolean, and an argument naming something the actor does not have applies
nothing and toasts "Option was not applied":

```js
const ok = await game.system.api.rmuTokenSetDodgeSkill('current', 'Acrobatics');
if (!ok) console.log('untrained, or no such option');
```

---

## 7. Hit points and power points

Both clamp to the actor's maximum and return the amount actually applied, which lets a
macro report what really happened.

```js
const healed = await game.system.api.rmuMacroAdjustHitPoints('current', 12);
ui.notifications.info(`Healed ${healed} hits.`);

await game.system.api.rmuMacroAdjustPowerPoints('current', -5);  // spend 5 PP
```

Power points floor at 0. Hit points may go negative.

---

## 8. Mounts

```js
// Prompt for an eligible mount within reach
game.system.api.rmuTokenMountAction('current');

// Mount a specific token
game.system.api.rmuTokenMountAction('controlled', 'targetTokenId');

// Get down
game.system.api.rmuTokenDismountAction('current');

// Force: skip the AP cost only (usually reserved for the GM - fixing a
// mis-booked action, or a narrative mount/dismount). Eligibility, reach and
// the pace reset still apply; no AP is booked.
game.system.api.rmuTokenMountAction('controlled', 'targetTokenId', { force: true });
game.system.api.rmuTokenDismountAction('current', { force: true });
```

Both return `true` when the ride actually changed. You need to own the rider; you do not
need to own the mount. Eligibility and the AP cost are enforced for you (`force`
skips the AP cost only).

---

## 9. GM tools: traps, falls, criticals, and random encounters

The first three act on a token **as the victim** - there is no attacker actor involved.
They are how you run a rockfall, a pit trap, or a critical you decided on yourself. The
last one acts on nobody in particular: it asks whether the party met anything on the road.

### rmuMacroTargetAttack(tokenIntent, opts)

Rolls a full attack against the token, with no attacker.

```js
game.system.api.rmuMacroTargetAttack('target', {
  sourceOfAttackName: 'Collapsing Ceiling',
  attackType: 'crush',   // 'melee' | 'ranged' | 'fall' | 'crush'
  chart: 'Crush',
  size: 4,
  bonus: 100
});
```

For a fall, give the height instead of a bonus:

```js
game.system.api.rmuMacroTargetAttack('target', {
  sourceOfAttackName: 'Cliff',
  attackType: 'fall',
  fallingHeight: 40,
  fallUnitOfHeight: 'feet'   // 'feet' or 'meters'
});
```

Falls and falling objects do not fumble.

### rmuMacroTargetCritical(tokenIntent, opts)

Applies a critical directly.

```js
game.system.api.rmuMacroTargetCritical('target', {
  sourceOfAttackName: 'Spiked Pit',
  criticalName: 'Puncture',
  severity: 'C',
  location: 'Leg',       // 'none' rolls the location
  extraHits: 5,
  bonus: 0
});
```

Locations are `Head`, `Arm`, `Arms`, `Torso`, `Chest`, `Abdomen`, `Leg`, `Legs`, `Other`,
or `'none'` to let the roll decide. Add `prompt: false` to skip the dialog and apply the
values as given, and `sourceIsSpell: true` when the source is magical.

### rmuMacroTargetCondition(tokenIntent, opts)

Applies hits and conditions with no critical at all - poison, exhaustion, environmental
damage.

```js
game.system.api.rmuMacroTargetCondition('target', {
  sourceOfAttackName: 'Swamp Fever',
  extraHits: 8,
  location: 'none',
  stun25: 2              // rounds of -25 stun
});
```

This one always opens its dialog so you can review the conditions before they land.

### rmuMacroRollEncounter(options)

> **This one needs the Creature Law module.** Chapter 15's biome list, its modifier
> tables and every encounter table ship with Creature Law - the system holds none of
> them. Without that module enabled the macro posts a warning and does nothing.

Opens the **Random Encounter** dialog, makes the rolls, and posts the result to chat.

```js
game.system.api.rmuMacroRollEncounter();
game.system.api.rmuMacroRollEncounter({ biome: 'Underground', hasWater: true });
```

It lives on `game.system.api` like everything else on this page, but everything it rolls
on belongs to Creature Law, so it is written up with that module's other commands:
**[[Creature Law APIs and Macros]]**.

---

## 10. Bonuses, penalties, and Action Points

### rmuAddQuickModifier(tokenIntent, source, value, path, duration, units)

Creates a timed Active Effect carrying a bonus or penalty.

```js
// +10 aura DB for 3 rounds
game.system.api.rmuAddQuickModifier('current', 'Blur', 10, 'db.aura', 3, 'rounds');

// -20 to a skill category for a minute
game.system.api.rmuAddQuickModifier('target', 'Deafened', -20, 'skills.Awareness', 60, 'seconds');

// +5 to a resistance
game.system.api.rmuAddQuickModifier('current', 'Ward', 5, 'resist.Channeling', 10, 'rounds');
```

Supported `path` values: `'db.aura'`, `'skills.<category>'`, `'resist.<realm>'`,
`'stats.<stat>'`. `units` is `'rounds'` or `'seconds'`.

### rmuAddActionPoints(tokenIntent, source, ap, rounds, options)

Grants (or removes) Action Points for a window of rounds. Returns the created
ActiveEffect, or `null` if it was refused.

```js
// 2 AP each round for 3 rounds
game.system.api.rmuAddActionPoints('current', 'Haste Potion', 2, 3);

// 1 AP penalty for 2 rounds, starting next round
game.system.api.rmuAddActionPoints('target', 'Leg Wound', -1, 2, { delay: true });
```

Things to know:

- The combat tracker recomputes round AP from the effect - there is nothing else to call.
- These effects stack, so repeated calls add up.
- AP lands from the last phase of the round downward, for bonus and penalty alike.
- A round can only lose its own AP budget, so spread a big penalty over more `rounds`
  rather than asking for one oversized `ap`.
- Created outside combat, the effect waits and anchors to the opening round.

---

## 11. Advanced: HUD and module development

The `rmuToken*` entry points below are the ones the actor sheet, the token HUD, and the
chat cards call internally. They skip the name lookup that the `rmuMacro*` functions do
and take the **resolved object** instead: an attack from `_attacks`, a spell from
`_castableSpells`, a skill item, an item id. Reach for them when you are building a HUD,
a module, or a sheet of your own and already have that object in hand.

They take the same token intent as everything else, so `'current'` and a `Token` you
already hold are equally valid.

### Deriving the objects first

The lists these functions read are derived data, not stored data. Call
`hudDeriveExtendedData()` on the actor before reading them or the arrays may be empty or
stale:

```js
const token = canvas.tokens.controlled[0];
await token.actor.hudDeriveExtendedData();

token.actor.system._attacks;         // attack entries
token.actor.system._castableSpells;  // spells that can be attacked with
token.actor.system._spells;          // spell groups -> lists -> spells
token.actor.system._skills;          // skill items
```

### rmuTokenAttackAction(tokenIntent, attack, options)

Rolls a physical attack from an entry in `actor.system._attacks`. AoE attacks post a
template-placement card instead of the attack dialog.

```js
const emma = canvas.tokens.placeables.find(t => t.document.name === 'Emma');
await emma.actor.hudDeriveExtendedData();
game.system.api.rmuTokenAttackAction(emma, emma.actor.system._attacks[0]);
```

### rmuTokenSCRAction(tokenIntent, spell, options)

Makes the spell casting roll for a spell object, the same roll
`rmuMacroCastSpellAction` makes once it has found the spell by name.

```js
const spell = actor.system._spells[0].spellLists[0].spells[0];
game.system.api.rmuTokenSCRAction('current', spell);
```

Power, concentration slots, AP, and prep consumption are all handled inside.

### rmuTokenSpellAttackAction(tokenIntent, spell, options)

Rolls the attack half of a directed spell, using the currently targeted tokens. An
elemental ball (`spellType === 'Eb'`) is redirected to the AoE flow automatically.

```js
const spell = actor.system._castableSpells.find(s => s.name === 'Shock Bolt');
game.system.api.rmuTokenSpellAttackAction('current', spell, {});
```

### rmuTokenSpellAoEAttackAction(tokenIntent, spell, options)

The AoE form, for `spellType === 'Eb'` spells. Posts the template-placement card. Needs at
least one target.

### rmuTokenSkillAction(tokenIntent, skillItem, maneuverOptions)

Rolls a maneuver for a skill item you already have, instead of naming it. Takes the same
`maneuverOptions` as [rmuMacroSkillAction](#5-skills-and-maneuvers).

```js
const skill = actor.system._skills.find(s => s.name === 'Perception');
game.system.api.rmuTokenSkillAction('current', skill, {});
```

Pass `null` as the intent to roll for an actor that is not on the scene, naming it in the
options:

```js
game.system.api.rmuTokenSkillAction(null, skill, {
  actor: game.actors.getName('Zaren Sul')
});
```

### rmuTokenResistanceRollAction(tokenIntent, resistName, options)

Opens the resistance dialog and rolls. `resistName` is one of `Channeling`, `Essence`,
`Mentalism`, `Physical`, `Fear`, `Arcane`.

```js
game.system.api.rmuTokenResistanceRollAction('current', 'Physical');
```

Several names may be given, as an array or a comma-separated string, and the **best** of
the actor's matching resistances is used - which is how a chat card offers one button for
an effect that several realms could resist:

```js
game.system.api.rmuTokenResistanceRollAction('current', 'Essence,Channeling');
```

Rolling this way also disables the matching resistance buttons on any open chat card.

### rmuTokenRestAction(tokenIntent, restOptions)

Opens the Rest dialog, then applies everything it resolves: hit points, power, innate
power, fatigue and stun recovery, removal of Staggered and Prone, expiry of timed effects,
and recovery credit toward injury windows.

```js
game.system.api.rmuTokenRestAction('current');

// For an actor not on the scene, pass a null intent and name the actor
game.system.api.rmuTokenRestAction(null, { actor: game.actors.getName('Zaren Sul') });
```

### rmuTokenBreakageRollAction(tokenIntent, itemId, options)

Rolls breakage for one item. Works on `coin`, `armor`, `equipment`, `weapon`, `shield`,
`ammo`, and `herb` items.

```js
const item = canvas.tokens.controlled[0].actor.items.getName('Arming Sword');
game.system.api.rmuTokenBreakageRollAction('current', item.id);
```

### rmuTokenToggleEquippedState(tokenIntent, itemId)

Cycles an item between carried and equipped (a dropped item becomes equipped).

```js
game.system.api.rmuTokenToggleEquippedState('current', item.id);
```

### rmuGetSkillDescription(skillItem)

Returns the skill's description text, falling back to the compendium entry the skill came
from. Takes no token - the item is enough.

```js
const text = await game.system.api.rmuGetSkillDescription(skillItem);
```

### rmuLedgerDump(actorName)

Console diagnostics for a combatant's AP and movement ledgers, and the derived movement
view (allowance, slot caps, dash gates). Returns the combatant for further inspection.

```js
game.system.api.rmuLedgerDump();               // the selected token
game.system.api.rmuLedgerDump('Zaren Sul');    // by actor name
```

Use it when the combat tracker shows something you did not expect, and include its output
when reporting a problem.

---

## 12. Quick reference

Every function takes a token intent as its first argument, except `rmuMacroRollEncounter`,
`rmuGetSkillDescription` and `rmuLedgerDump`. The **`rmuMacro`** names look the action up by name, which is what
most hotbar macros want; the **`rmuToken`** names in
[section 11](#11-advanced-hud-and-module-development) take an object you already hold.

**Everyday macros**

| Function | Purpose |
| --- | --- |
| `rmuMacroAttackAction(intent, name, spec, chart, handed, opts)` | Roll one of the actor's attacks |
| `rmuMacroCastSpellAction(intent, list, spell, opts)` | Spell casting roll |
| `rmuMacroItemSCRAction(intent, item, spell, opts)` | Cast a spell from an item (Attunement, spends the charge) |
| `rmuMacroSkillAction(intent, skill, spec, opts)` | Skill maneuver roll |
| `rmuMacroRollParry(intent, opts)` | Roll the elected parry weapon's skill |
| `rmuTokenSetDodgeOption(intent, level)` | Set dodge stance |
| `rmuTokenSetBlockOption(intent, level)` | Set block stance |
| `rmuTokenSetOtherDB(intent, db)` | Set flat other DB |
| `rmuTokenSetDodgeSkill(intent, skill)` | Set the skill the dodge rolls against |
| `rmuTokenSetActiveMovement(intent, name)` | Set the active movement mode |
| `rmuMacroAdjustHitPoints(intent, delta)` | Change hit points |
| `rmuMacroAdjustPowerPoints(intent, delta)` | Change power points |
| `rmuTokenMountAction(intent, mountIntent, {force})` | Mount |
| `rmuTokenDismountAction(intent, {force})` | Dismount |
| `rmuMacroTargetAttack(intent, opts)` | Attack from a trap, fall, or hazard |
| `rmuMacroTargetCritical(intent, opts)` | Apply a critical by hand |
| `rmuMacroTargetCondition(intent, opts)` | Apply hits and conditions only |
| `rmuMacroRollEncounter(opts)` | Roll a random encounter (needs Creature Law) |
| `rmuAddQuickModifier(intent, src, value, path, dur, units)` | Timed bonus or penalty |
| `rmuAddActionPoints(intent, src, ap, rounds, opts)` | Grant or remove Action Points |

**HUD and module development**

| Function | Purpose |
| --- | --- |
| `rmuTokenAttackAction(intent, attack, opts)` | Attack from an `_attacks` entry |
| `rmuTokenSCRAction(intent, spell, opts)` | Casting roll for a spell object |
| `rmuTokenSpellAttackAction(intent, spell, opts)` | Directed spell attack roll |
| `rmuTokenSpellAoEAttackAction(intent, spell, opts)` | Elemental ball / AoE placement |
| `rmuTokenSkillAction(intent, skillItem, opts)` | Maneuver for a skill item |
| `rmuTokenResistanceRollAction(intent, name, opts)` | Resistance roll |
| `rmuTokenRestAction(intent, opts)` | Rest and recover |
| `rmuTokenBreakageRollAction(intent, itemId, opts)` | Item breakage roll |
| `rmuTokenToggleEquippedState(intent, itemId)` | Cycle equipped state |
| `rmuGetSkillDescription(skillItem)` | Skill description text |
| `rmuLedgerDump(actorName)` | Console diagnostics |

---

## 13. Troubleshooting

**"No token found for macro intent"** - nothing is selected or targeted, or more than one
is. Try `'current'` so the macro falls back to your character's token.

**"You do not have permissions to perform this action on the token"** - you do not own
that actor. A GM must run it, or the actor's ownership must be changed.

**"This attack was not found on the token for this macro"** - one of `attackName`,
`specialization`, `chart`, or `handed` does not match. Copy all four from the sheet
exactly as it lists them.

**"Skill ... not found"** - the skill name or specialization does not match the sheet.
Names are matched case-insensitively, but spelling and specialization must agree.

**An `rmuToken*` call finds nothing on a fresh actor** - the derived lists are empty until
`await actor.hudDeriveExtendedData()` has run. See
[section 11](#deriving-the-objects-first).

**"Random encounters need the Creature Law module"** - `rmuMacroRollEncounter` has
nothing to roll on. Enable Creature Law; the biomes, the modifier tables and the
encounter tables all live there.

**Nothing happens at all** - open the console (F12). Failures are logged with an `rmu:`
prefix, and most refusals also post a notification.

**A macro seems to finish before its chat card appears** - you did not `await` it. Add
`await` in front of the call.


