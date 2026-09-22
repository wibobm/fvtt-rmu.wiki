# Rolling from Chat

You can type dice rolls directly into the chat sidebar with the standard Foundry `/r` command. RMU adds open-ended dice modifiers, and an actor's stats and resistances can be used in the formula.

These are bare dice rolls. They do not open a dialog, do not apply difficulty, injury, encumbrance or armor penalties, and do not produce an RMU result card. For a full maneuver see [[Maneuver Rolls]]; to drive the same dialogs from a macro see [[APIs and Macros]].

## Open-ended rolls

Add a modifier to `d100` to make the roll open-ended.

| Formula | Behaviour | Used for |
| --- | --- | --- |
| `/r d100oe` | Open-ended high **and** low | Maneuvers, resistance rolls, breakage, SCR |
| `/r d100ou` | Open-ended high only | Attack rolls |
| `/r d100` | No open-ending | Fumbles and criticals |

**High:** a result of 96 or more is rolled again and added, repeating for as long as the new roll is 96 or more.

**Low:** a result of 5 or less is rolled again and the second roll is *subtracted*. Rolling low open-ends only once - the subtracted roll never open-ends again, however low it is. So a 3 followed by a 40 gives -37.

## Using actor values in a formula

Select a token first (or have a character assigned to your user). The values come from that actor.

```
/r 1d100oe + @St
```

Stat keys give the stat **bonus**, not the 1-100 stat value.

| Key | Stat | Key | Stat |
| --- | --- | --- | --- |
| `@Ag` | Agility | `@Pr` | Presence |
| `@Co` | Constitution | `@Qu` | Quickness |
| `@Em` | Empathy | `@Re` | Reasoning |
| `@In` | Intuition | `@SD` | Self Discipline |
| `@Me` | Memory | `@St` | Strength |

Resistances give the total resistance roll bonus, including stat, level, racial, armor and any active effects.

| Key | Resistance |
| --- | --- |
| `@resist.Channeling` | Channeling |
| `@resist.Essence` | Essence |
| `@resist.Mentalism` | Mentalism |
| `@resist.Physical` | Physical |
| `@resist.Fear` | Fear |

`@initiativeModifier` gives the actor's initiative bonus excluding Quickness.

## Examples

```
/r d100oe                        A bare open-ended maneuver roll
/r 1d100oe + @St                 Open-ended, plus the Strength bonus
/r 1d100oe + @resist.Physical    A physical resistance roll
/r 1d100ou + 85                  An attack roll at OB 85
/r 1d100oe + @Ag - 30            Agility bonus against a Hard maneuver
```

## Notes

* Actor values are only available on Character and Creature actors.
* Rolls made this way are ordinary Foundry chat rolls. They are not recorded against the combat tracker and cannot be applied to a target.
