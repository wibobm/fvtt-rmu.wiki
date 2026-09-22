On this page:

* Conditions tab
  * Top of the Conditions tab
  * Fortitude (gritting your teeth through the pain)
  * Middle of the Conditions tab
  * Bottom of the Conditions tab

## Conditions tab

All conditions (injury penalties, maneuver penalties, stuns, bleeds, etc) are shown on the actor sheet on the **Conditions** tab.

In this example, the Big Angry Bear has 1 round of a -25 stun currently active and has an injury to its abdomen on the left size that has left it bleeding heavily.

![Conditions tab](https://github.com/wibobm/fvtt-rmu/blob/main/assets/screenshots/conditions_tab.png?raw=true)

### Top of the Conditions tab

* **Injury Penalties**
  * **Hit loss** (calculated automatically).
  * **Critical injuries** (calculated automatically from the Injuries table at the bottom of the tab).
  * **Stuns** (calculated automatically from Stun panel).
  * **Fatigue** (changed manually in steps of -5). Note that the Fatigue penalty can only reach -50. If the character sustains more fatigue at this stage you will need to add is an an injury, not as fatigue. At the moment you must do this manually.
* **Maneuver Penalties**
  * **Encumbrance** (calculated automatically from the [[Inventory]] tab).
  * **Armor** (calculated automatically from armor suits or pieces that are equipped on the [[Inventory]] tab).
  * **Grappled** (calculated automatically automated from any damage applied from chat cards and can also be changed manually in steps of 5% for other sources).
* **Stuns**
  * Stuns are calculated automatically from any damage applied from chat cards and can also be changed manually for other sources.
  * If the [[Combat Tracker]] is active, the largest stun will be removed during the upkeep phase.
* **Other sources**
  * The Staggered and Prone states are calculated automatically from any damage applied from chat cards and can also be changed manually for other sources.
  * Total bleeding per round is calculated from all accumulated injuries shown in the the Injuries table at the bottom of the tab. If the [[Combat Tracker]] is active, bleed damage is applied automatically during the upkeep phase.

### Fortitude (gritting your teeth through the pain)

Rolling the **Fortitude** skill (Brawn) and pressing **Apply** on its chat card creates a
Fortitude effect on this tab. While it lasts, it offsets a share of your injury penalties
(hit loss, criticals, stun, fatigue - never grapple) on every roll automatically:

* **Absolute Success** - the whole penalty on the first round, half after that.
* **Success** - half. **Partial Success** - a quarter.
* **Absolute Failure** - no effect; you take a plain -20 Fatigue instead.

It runs one round per full 20 the roll cleared 101 (minimum one), only the most recent
roll applies, and it ends with the combat. Nothing to enter in any dialog - attack,
skill, and spell rolls all read it on their own and show a "Fortitude" line in the
roll's breakdown.

### Middle of the Conditions tab

* **Endurance Rolls** showing roll buttons for physical and mental endurance rolls (see [[Maneuver Rolls]] for more details).
* **Add Injury, Poison or Effect** showing the **Add Effect** button which will open the Add Effect dialog where you can add injuries, poisons and other effects to the character.

  ![Add Injury, Poison or Effect dialog](https://github.com/wibobm/fvtt-rmu/blob/main/assets/screenshots/conditions_add_injury_dialog.png?raw=true)

### Bottom of the Conditions tab

Currently this only shows the Injuries table where you can edit or remove injuries (e.g., because of healing).

**Coming soon**:
* Poisons and diseases table
* Effects table
* Recovery rolls for injuries