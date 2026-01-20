On this page:

* [The **Arms** tab](#the-arms-tab)
* [Movement](#movement)
* [Single target attacks](#single-target-attacks)
  * Making a melee or ranged attack
    * Fumbles
    * Breakages
  * Making a directed spell attack
* [Area attacks](#area-attacks)
  * Making an area attack
  * Making an area spell attack
* [Defenses](#defenses)
  * Set defenses

## The **Arms** tab

A character's or creature's attacks and defenses are all shown on their actor sheet on the **Arms** tab. The top half of the tab shows the movement block and available defenses. The bottom half shows all available attacks which could be natural attacks, innate attacks from talents, or from weapons available in the [[Inventory]] tab.

![Arms tab](https://github.com/wibobm/fvtt-rmu/blob/main/assets/screenshots/arms_tab.png?raw=true)

If an attack is from a weapon in the inventory, you can equip and unequip it directly in the Arms tab by clicking the "Hand" icon in the first column. If a weapon is not equipped, or is not available (e.g., it is broken) then it will be greyed out.

## Movement

The movement block shows how far you can move. If you are encumbered, it will grey out any pace you cannot reach. You can change the movement mode in the header (running, swimming, flying, etc.).

## Single target attacks

### Making a melee or ranged attack

1. Make sure you target your opponent's token.

![Targeting the Big Angry Bear](https://github.com/wibobm/fvtt-rmu/blob/main/assets/screenshots/arm_target.png?raw=true)

2. Open your actor sheet on the **Arms** tab.
3. Select the attack you want to make and click the **Attack** button in the **Total OB** column. This button shows the OB for the attack. If you hover over it, it will change to "ATTACK".

![Targeting the Big Angry Bear](https://github.com/wibobm/fvtt-rmu/blob/main/assets/screenshots/arms_attack_button.png?raw=true)

4. It will then open the Attack dialog. Fill out any relevant values and ask the GM if there are any other modifiers to add to the OB roll. Note that the system will try to pre-populate as many fields as it can: range interval, size modifiers, positional modifiers and higher ground based on the positions of the token, their facing and their canvas height difference.

   **IMPORTANT: You must give time for your opponent to respond, and set their defenses on their own actor sheet.**

![Attack dialog](https://github.com/wibobm/fvtt-rmu/blob/main/assets/screenshots/arms_attack_dialog.png?raw=true)

5. Once you have confirmed the defender is ready and asked the GM for any other modifiers, click Ok and it will roll the attack and any critical and send the result to the chat sidebar.

![Attack result chat card](https://github.com/wibobm/fvtt-rmu/blob/main/assets/screenshots/arms_attack_result.png?raw=true)

6. If you did damage or injuries, you can click the "Apply Damage" to transfer it to the opponent. Some injuries show as icons on the token, like stun or bleeding.

![Token showing damage effects](https://github.com/wibobm/fvtt-rmu/blob/main/assets/screenshots/arms_token_damage.png?raw=true)

7. Your opponent can see the full damage on their [[Conditions and effects]] tab.

![Actor sheet showing damage on Conditions tab](https://github.com/wibobm/fvtt-rmu/blob/main/assets/screenshots/arms_actor_damage.png?raw=true)

#### Fumbles

If you roll a fumble it will be shown in the chat card.

![Fumble chat card](https://github.com/wibobm/fvtt-rmu/blob/main/assets/screenshots/arms_fumble.png?raw=true)

Click the **Roll Fumble** button at the bottom of the chat card. The result of the fumble will be shown on the next chat card.

![Fumble result](https://github.com/wibobm/fvtt-rmu/blob/main/assets/screenshots/arms_fumble_result.png?raw=true)

If the fumble results in damage, click the **Apply Damage** button to transfer the damage to your character sheet.

#### Breakages

If you roll a natural 33 or 77 in an attack you must roll for Breakage. This will be included in any attack chat card result after the roll information and before any damage or critical information.

![Breakage chat card](https://github.com/wibobm/fvtt-rmu/blob/main/assets/screenshots/arms_breakage.png?raw=true)

Click the **Roll Breakage** button, and if damage is done, click the **Apply Damage** button to reduce the Strength of the weapon you used in the attack.

![Breakage result](https://github.com/wibobm/fvtt-rmu/blob/main/assets/screenshots/arms_breakage_result.png?raw=true)

### Making a Directed Spell attack

See the [[Spells]] page for making a Directed Spell attack. Other than the preliminary SCR roll, the attack follows the same process as melee and ranged attacks.

## Area Attacks

### Making an area attack

1. Some attacks, particularly innate attacks from talents, affect an area. Select the target you want to target as the "center". Then click the **Attack** button on the **Arms** tab.

![Area attack](https://github.com/wibobm/fvtt-rmu/blob/main/assets/screenshots/arms_aoe_attack.png?raw=true)

2. The system will try to optimize the location of the area to capture as many targets as possible, and also try to get them into on the center line (for line and cone attacks) or inside the area (for spherical attacks). It places a template showing what is covered and creates a chat card showing the targets and any size adjustments because of their location.

![Area attack template](https://github.com/wibobm/fvtt-rmu/blob/main/assets/screenshots/arms_aoe_template.png?raw=true)

3. You can move the template using the arrow buttons on the chat card.

![Area attack template chat card](https://github.com/wibobm/fvtt-rmu/blob/main/assets/screenshots/arms_aoe_template_chat.png?raw=true)

4. Once you are happy, return to the **Arms** tab. You will see the attack button is pulsing to show it is "armed" and ready to fire.

![Area attack button in armed state](https://github.com/wibobm/fvtt-rmu/blob/main/assets/screenshots/arms_aoe_attack_half_state.gif?raw=true)

5. Clicking the button again will open the area attack modifier dialog. Fill in any details, asking the players or GM to confirm their state.

![Area attack modifier dialog](https://github.com/wibobm/fvtt-rmu/blob/main/assets/screenshots/arms_aoe_attack_dialog.png?raw=true)

6. Once you hit Ok, it will roll the attack and any criticals for each target and generate a normal attack chat card for each target with an **Apply Damage** button.

### Making an area Spell attack

These follow the same process as innate area attacks but are found on the [[Spells]] tab.

## Defenses

* The **Armor** block is generated from any suits or pieces of armor you have equipped on the [[Inventory]] tab.
* The **Shield** block shows the current shield equipped and how many blocks it has remaining.
* The **Parry** block is coming soon. For now, any parry amount must be added to the other DB section and tracked manually (remembering to also reduce any OB by a similar amount when making the attack with the weapon).
* The **Defense Bonus** block shows DB from Quickness, armor (quality/magic) and allows you to select which type of **Dodge** or **Block** you are using. These must be set before an attack roll is made against you for them to have any effect.
