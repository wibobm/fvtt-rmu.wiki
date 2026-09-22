# Combat Tracker


## Initiative Phase (Read)

The 1st Phase of each round each combatant should elect their defensive stance per the Rules. This is important because partial dodge or block require concentration and this impacts the pace of movement for each combatant. The combat tracker does not have a true Initiative Phase. It's assumed the GM will remind everyone on a new round to adjust their defensive stance and declare 1 AP of melee which is permitted in Faster Rounds (2 or 4 Phase).

## Combat Encounter

When you create a new combat encounter you are given the option to select, for each combat, the number of phases per round (1 Faster, 2 or 4 Tactical). The more phases per round the more fluid and tactical the combat becomes.

![Combat Tracker showing option to select number of phases per round](https://github.com/wibobm/fvtt-rmu/blob/main/assets/screenshots/combat_tracker.png?raw=true)

## Action Tracking
After initiative is Rolled you see the *Action Tracking* card for the combatants you control. On your turn, you can select the action(s) for your character, and the number of actions selectable is determined by the Action Phases per Round being used by the GM and your Action Points usually 4 AP.

<img width="800" alt="action_tracking" src="https://github.com/user-attachments/assets/3dac0daf-8ad3-4bcd-a065-b9d94e572c2a" />

Selecting the action is completed by left clicking on the first empty chip slot, which will open
the action menu, where you can further select an action category and then a subsequent action. On subsequent turns you can shift-click on an unspent AP continue the current action or when the turn advances any unspent AP will be automatically allocated to the in-progress action.


### Competing Actions

Once sufficient APs have been used on an action, a Ready prompt will appear which will highlight that the
action can be rolled, as well as any penalty that exsits for using less than optimal AP. This example shows what **Melee** ready would look like at 4 AP, 3 AP and 2 AP

<img width="300"  alt="ready-action" src="https://github.com/user-attachments/assets/e8c12920-70df-4267-98b6-fa9b9b1b5db3" />

### Holding Actions
If an action is fully paid (usually 4AP), you have the option to **hold** that action so it can be used as an instaneous action on following turn or Round. This is done by clicking on the green ready button and
selecting "Hold" [will also automatically add the hold status if you end your turn without completing the
maneuver]. This will then add a concentration hold action, and the action can then be triggered by rolling the
maneuver (i.e. attack, or spell etc), which will then remove the concentration held action. This concentration action works like any other, doubling the AP cost of any actions performed while concentrating. The held action can be removed at any time if you no longer wish to hold the action, by clicking on the held concentration chip and then selecting "Cancel Hold".

<img width="800"  alt="hold_actions" src="https://github.com/user-attachments/assets/6785d560-65d1-4646-9783-17a81e227360" />

### Concentration
Concentration is tracked on your card. Single concentration doubles AP costs and double concentrations
quadruples AP costs and restricts movement to Creep. The second concentration requires a successful Mental Focus manoeuvre or both
concentration acitons are lost (not automated but combat card will hint). Movement while concentrating is
limited to ½ BMR under single concentration and move limited to creep pace if double concentration is being
used.

1. No Concentration
2. 1 Concentration - 1/2 BMR, All AP costs for actions cost x2
3. 2 Concentration - 1/2 BMR, All AP costs for actions cost x4, movement restricted to Creep Pace, Must make Mental Focus roll every round to maintain.

<img width="400" alt="movement_c" src="https://github.com/user-attachments/assets/5ad67526-2b91-4e83-94db-333b71dd3063" />

### Stagger

If a combatant suffers a staggered effect, the next AP the character has to spend will be consumed by this effect. This will be indicated in the tracker as as staggered chip which will indicate that they have lost that AP and may not Act unless they have additional AP to spend on that phase. 

Any previous APs spent on the current action are not lost and the action can be continued in the
following phase IF they can still Act. 

Example: _Staggered on the 4th phase with no more AP to spend with 3 AP already allocated into Melee will cause you to lose your melee attack unless you are in Open Rounds._

<img width="200" alt="stagger" src="https://github.com/user-attachments/assets/ca772fbd-de2d-4b84-9882-f8ed29471fae" />


### Dodge & Block Election
You can change your defensive stance for dodge or block freely on or before you have spent your 1st AP in a
round. After that the GM can edit your AP elections.

### Parry
Parry is automated and can be actioned via the combat tracker or the character sheet (Arms tab).
Pick what you parry with by clicking the **Next Parry** line (or the shield toggle on the Arms tab),
spend at least 1 AP on melee, and the parry slider appears. The number above the slider (for
example "25 of 82") shows how much you have set aside out of what your weapon has left this
round - hover it (there is a small info icon) to see the full breakdown.

<!-- SCREENSHOT NEEDS RETAKE: two-row Next Parry line (readout above, chip + slider + end label below) -->
<img width="400" alt="parry" src="https://github.com/user-attachments/assets/69d12e23-d0fa-474e-9ecc-d1aa80b71567" />

The coloured chip shows where you stand, and the label at the end of the line says it in words:

* **Green chip / "Ready"** - your parry will apply to the next attack.
* **Amber chip / "Adjust"** - you are ready but nothing is allocated; slide the slider up or the
  next attack gets no parry. Leaving it at 0 on purpose is a real tactic: let a weak attacker
  swing and keep your parry for the dangerous one.
* **Flashing chip + green "Roll" button** - a parry manoeuvre is owed. Click the **Roll**
  button to roll it. (Clicking the chip itself opens your parry history.)
* **"Missed"** - the roll failed. The next attack gets no new parry; after it resolves you may
  roll again.
* **"Out of OB"** - your weapon's offensive bonus is fully spent for the round.
* **"Held"** - see [Hold Parry](#hold-parry-and-hold-block) below.

Allocated parry counts against **all attacks from that opponent** for the rest of the round.
Parrying a further opponent needs a fresh allocation and a successful parry manoeuvre. Attacks
from your flank or rear reduce what a parry buys - the history shows the arithmetic (for
example `80-25=55`: you spent 80, the flank ate 25, 55 defended you).

Click any parry chip to open the **parry history**: one row per attack showing the parry that
applied, with an info icon for the details, and click-to-ping the attacker. The GM gets repair
tools in the same menu.

<!-- SCREENSHOT NEEDS RETAKE: parry history menu with FOE / PARRY columns -->
<img width="400" alt="parry_roll" src="https://github.com/user-attachments/assets/6a719855-9e2a-420a-8fd9-651f4a350c30" />

### Shield Block
Shield block can be actioned via the combat tracker or the character sheet (Arms tab). You need
a shield equipped **and a block stance declared** (Passive, Partial or Full - Partial and above
need concentration). Blocks are counted **per attack**, not per opponent, so an opponent with
several attacks needs a separate block against each one.

The **Shield Block** line shows one chip per block your shield can attempt this round:

* **Dashed outline** - a potential block, not yet rolled for.
* **Green chip / "Ready"** - the next attack will be blocked. Your first block each round is
  free; later ones must be unlocked with a shield manoeuvre.
* **Flashing chip + green "Roll" button** - a shield manoeuvre is owed. Click **Roll**. A
  failed roll still uses up a slot (it turns amber). For the GM, clicking the flashing chip
  opens a menu to force the result instead.
* **Solid, bordered chip** - a block already spent on an attack (click it to ping the attacker).
* **"n of m used"** - shown at the end of the line once every block is consumed.
* **"Not available"** - the shield cannot block this round: it is committed to parry, was used
  to attack, or **no block stance is declared**. Hover the text to see which.
* **"Held"** - see [Hold Block](#hold-parry-and-hold-block) below.

### Hold Parry and Hold Block
Sometimes you want to *save* a readied parry or block - let the weak attacker connect and keep
your defense for the dangerous one. The GM menu on a ready parry or block offers **Hold
Parry** / **Hold Block**: the next attack is deliberately not defended and does **not** consume
what you have readied; the hold then releases by itself and you are ready again. The chip shows
a hand icon and the end of the line reads **"Held"** while a hold is active. (Attacks the
defense could never have applied to - from the rear, for instance - do not use up the hold.)

### Adrenal Maneuvers

Adrenal Maneuvres are now supported, with preparation requiring [Concentration](#Concentration), round-by-round duration tracking, and chat notifications to apply benefits. At the start of a round, adrenal preparation(s) can be selected in the **Other** action category of the AP menu, and each will then add an adrenal preparation concentration chip. Up to 2 adrenal preperations can be done in a single round, requiring double concentration when the second one is allocated (requires a Mental Focus
manoeuvre each round to maintain, which if failed means both concentration actions are lost).

* Adrenal Speed - additional AP to spend in a round or loss of AP on absolute failure.
* Adrenal Strength
* Adrenal Defense - reduces cost of Dodge elections or prevents Dodge altogether on absolute failure
* Adrenal Focus

<img width="400" alt="adrenals" src="https://github.com/user-attachments/assets/9e6b25ad-24af-4dce-8326-7df2d8951b6d" />

When 4 AP of action is accumulated during spanning Adrenal Prep concentration the Combat Tracker will notify you to roll the adrenal skill(s),
highlighted with the green ready indicator.

<img width="200"  alt="roll_adrenal" src="https://github.com/user-attachments/assets/f3d9d92a-7ce0-4cbe-8d22-fd7bb80d420b" />

You can then roll the adrenal skill(s) as with any other skill and if successful, the manoeuvre chat card will
have an apply button to allocate the effect to the character. This will then appear on the bottom of the
conditions tab.

<img width="400"  alt="adrenal_roll" src="https://github.com/user-attachments/assets/05df37e8-0028-44ca-8242-26e890c48f42" />

### Kata
Multi-attack Katas are tracked swing by swing. The kata attack action is added, the same as with a normal
melee attack action, but when the attacks are rolled the tracker will show the count down for each attack being
completed and the attack roll card will automatically apply the multi-attack penalty. The 1st attack of a Kata will
show the count down on the number of attacks. When all attacks have been rolled the completed end
marker on the action will appear (check).

<img width="600"  alt="kata" src="https://github.com/user-attachments/assets/50d99e6a-28c7-4f00-8444-e5d2e75789fe" />


### Drop Pone / Stand Up

The **drop prone** and **stand up** actions are automated, so if either action is selected, the prone condition will be checked/unchecked in the conditions tab of the character sheet when the action is completed.

### Spell Preparation

Once you start spell preparation you will be under [Concentration](#Concentration).  

While your preparing your spell you don't spend AP on the Spell Cast itself. You stay under Spell Preparation
[Concentration](#Concentration) until you have accrue 1 or 2 rounds worth of preparation, then you begin your spell casting. The
1st AP you spend on "Spell Cast" will stop the Spell Preparation so you don't have to end it manually. If you
spend 1 AP on Spell Cast before being under a complete 1 round (4 AP) of Spell Preparation Concentration
you won't get any credit for being under Spell Preparation Concentration in the spell casting dialog.

### Free Actions

Each combatant gets one **Free Action** (0 AP) per round from the Free Action menu;
picking the same thing again later in the round costs 1 AP. Most free actions (drop an
item, quick draw) complete the moment you pick them. **Fortitude** and **Perception**
are different: the pick reserves the free action and stays open until you actually roll
the skill - the roll completes it at 0 AP. Rolling with a real AP spend instead (a full
Perception search) releases the unused reservation so your free action comes back.

### Talents

* **Additional Limb Pairs** talent is used to limit equipped weapons and how many attacks can be made with Kata.
* **Quickdraw** and  **Quickload** talents impact AP cost in Combat Tracker, and the quick draw/quick load actions will
appear in the free action section.

### Game Settings

These Game Settings directly impact Combat and should be reviewed for a campaign.

* **Minimum Combat Zone** In some campaigns it's desirable to allow adjacent grids to engage in melee even when actors might be small, tiny or minuscule. This option allows you to expand the minimum combat zone of any actor on a scene.
* **Open Rounds** This optional setting when enabled allows combatants to carry over in-progress actions into a new round.
* **Optional Roll Initiative on new Roiund** Enable this if you prefer to reroll iniative on the start of each new round.

### Credits

Significant content on this page was contributed by flpster on Discord.
