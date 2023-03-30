Welcome to the GS2-TLA-map wiki!

Character RAM entries are 332 (0x14C) bytes long, both for PCs and Enemies.

There are 8 PCs and their entries begin at #02000520, while there can be up to 6 Enemies and their entries begin at #020308C8: 

<table>
<tr><th>PC Addresses </th><th>Enemy Addresses</th></tr>
<tr><td>

| Address | char_slot | Name |
| :--- | :--- | :--- |
| 02000520 | 00 |  Isaac  |
| 0200066C | 01 |  Garet  |
| 020007B8 | 02 |  Ivan  |
| 02000904 | 03 |  Mia  |
| 02000A50 | 04 |  Felix  |
| 02000B9C | 05 |  Jenna  |
| 02000CE8 | 06 |  Sheba  |
| 02000E34 | 07 |  Piers  |
</td><td>

| Address | char_slot |
| :--- | :--- |
| 020308C8 | 80 |
| 02030A14 | 81 |
| 02030B60 | 82 |
| 02030CAC | 83 |
| 02030DF8 | 84 |
| 02030F44 | 85 |
</td></tr> </table>


In either case, a unit's RAM data is arranged the same way, with its contents as follows:

| Address | Relative Offset | Description |
| :--- | :--- | :--- |
| <sub>Name  | 0x000 | <sub>The unit's name. PCs have an imposed limit of 5 chars, while enemies use the full length. |
| <sub>Level | 0x00F | <sub>The character's level. Caps a 99 in-game. |
| <sub>Base Max HP | 0x010 | <sub>The unit's Base HP stat. Boosted by the Power Bread item directly, and scaled by classes/etc. |
| <sub>Base Max PP | 0x012 | <sub>The unit's Base PP stat. Boosted by the Cookie item directly, and scaled by classes/etc. |
| <sub>HP % | 0x014 | <sub>What HP percentage the unit has. Appears to be out of 1024 so maybe HP% * 10 (HP permille). |
| <sub>PP % | 0x016 | <sub>What PP percentage the unit has. Appears to be out of 1024 so maybe HP% * 10 (HP permille). |
| <sub>Base Attack | 0x018 | <sub>The unit's Base Attack stat. Boosted by the Apple item directly, and scaled by classes/etc. |
| <sub>Base Defence | 0x01A | <sub>The unit's Base Defence stat. Boosted by the Hard Nut item directly, and scaled by classes/etc. |
| <sub>Base Agility | 0x01C | <sub>The unit's Base Agility stat. Boosted by the Mint item directly, and scaled by classes/etc. |
| <sub>Base Luck | 0x01E | <sub>The unit's Base Luck stat. Boosted by the Lucky Pepper item directly, and scaled by classes/etc. |
| <sub>Base Turns | 0x01F | <sub>The unit's Base Turn count. |
| <sub>Base HP Recovery | 0x020 | <sub>The unit's Base HP Recovery value. |
| <sub>Base PP Recovery | 0x021 | <sub>The unit's Base PP Recovery value. |
| <sub>[unused] | 0x022 | <sub>Two unused bytes. |
| <sub>Base Venus ePower | 0x024 | <sub>Base Venus Elemental Power. Fluctuates with Djinn use, but not directly boosted by summon use. |
| <sub>Base Venus eResist | 0x026 | <sub>Base Venus Elemental Resistance. Fluctuates with Djinn use, but not directly altered by buffs/debuffs. |
| <sub>Base Mercury ePower | 0x028 | <sub>Base Mercury Elemental Power. Fluctuates with Djinn use, but not directly boosted by summon use. |
| <sub>Base Mercury eResist | 0x02A | <sub>Base Mercury Elemental Resistance. Fluctuates with Djinn use, but not directly altered by buffs/debuffs. |
| <sub>Base Mars ePower | 0x02C | <sub>Base Mars Elemental Power. Fluctuates with Djinn use, but not directly boosted by summon use. |
| <sub>Base Mars eResist | 0x02E | <sub>Base Mars Elemental Resistance. Fluctuates with Djinn use, but not directly altered by buffs/debuffs. |
| <sub>Base Jupiter ePower | 0x030 | <sub>Base Jupiter Elemental Power. Fluctuates with Djinn use, but not directly boosted by summon use. |
| <sub>Base Jupiter eResist | 0x032 | <sub>Base Jupiter Elemental Resistance. Fluctuates with Djinn use, but not directly altered by buffs/debuffs. |
| <sub>Max HP | 0x034 | <sub>The unit's Max HP. Fluctuates with gear, class changes, etc. |
| <sub>Max PP | 0x036 | <sub>The unit's Max PP. Fluctuates with gear, class changes, etc. |
| <sub>Current HP | 0x038 | <sub>The unit's Current HP. Fluctuates with gear, class changes, etc. |
| <sub>Current PP | 0x03A | <sub>The unit's Current PP. Fluctuates with gear, class changes, etc. |
| <sub>Attack | 0x03C | <sub>The unit's Attack. Fluctuates with gear, class changes, etc. |
| <sub>Defence | 0x03E | <sub>The unit's Defence. Fluctuates with gear, class changes, etc. |
| <sub>Agility | 0x040 | <sub>The unit's Agility. Fluctuates with gear, class changes, etc. |
| <sub>Luck | 0x042 | <sub>The unit's Luck. Fluctuates with gear, class changes, etc. |
| <sub>Turns | 0x043 | <sub>The unit's Turn count. Can be adjusted by gear, although the gear attribute that does this is unused. |
| <sub>HP Recovery | 0x044 | <sub>The unit's HP Recovery value. Can be adjusted by gear. |
| <sub>PP Recovery | 0x045 | <sub>The unit's PP Recovery value. Can be adjusted by gear. |
| <sub>[unused] | 0x046 | <sub>Two unused bytes. |
| <sub>Venus ePower | 0x048 | <sub>Base Venus Elemental Power. Draws from Base Value and can be boosted via summon buffs. |
| <sub>Venus eResist | 0x04A | <sub>Base Venus Elemental Resistance. Draws from Base Value and can be altered by temporary buffs/debuffs. |
| <sub>Mercury ePower | 0x04C | <sub>Base Mercury Elemental Power. Draws from Base Value and can be boosted via summon buffs. |
| <sub>Mercury eResist | 0x04E | <sub>Base Mercury Elemental Resistance. Draws from Base Value and can be altered by temporary buffs/debuffs. |
| <sub>Mars ePower | 0x050 | <sub>Base Mars Elemental Power. Draws from Base Value and can be boosted via summon buffs. |
| <sub>Mars eResist | 0x052 | <sub>Base Mars Elemental Resistance. Draws from Base Value and can be altered by temporary buffs/debuffs. |
| <sub>Jupiter ePower | 0x054 | <sub>Base Jupiter Elemental Power. Draws from Base Value and can be boosted via summon buffs. |
| <sub>Jupiter eResist | 0x056 | <sub>Base Jupiter Elemental Resistance. Draws from Base Value and can be altered by temporary buffs/debuffs. |
| <sub>Psynergy List | 0x058 | <sub>This is where up to 32 PC Abilities are held (Enemy abilities are handled differently). Each Psy/ability is stored as a 32-bit value, although IDs are treated as 16-bit values. <br />Abilities make use of bit flags, which are as follows:. <br />`0x3FFF` = Ability ID<br />`0x4000` = Item Ability<br />`0x8000` = Class Ability<br />Any abilities without bit flags 0x4000/0x8000 are Native/Innate abilities, and will not be forgotten. |
| <sub>Item List | 0x0D8 | <sub>The unit's inventory, which can hold up to 15 items. Each item is stored as a 16-bit value. <br />Items make use of bit flags, which are as follows:. <br />`0x01FF` = Item ID<br />`0x0200` = Item is Equipped<br />`0x0400` = Item is Broken<br />`0xF800` = Item quantity, capped at 30 of a single item. |
| <sub>[unused] | 0x0F6 | <sub>Two unused bytes. |
| <sub>Djinn Ownership<br />Venus<br />Mercury<br />Mars<br />Jupiter | <sub>Flags</sub><br />0x0F8<br />0x0FC<br />0x100<br />0x104 | <sub>Each element has 20 Djinn, and therefore each element uses 20 bit flags to mark ownership of specific Djinn, occupying a 32-bit space per element. All other flags are unused.|
| <sub>Djinn State<br />Venus<br />Mercury<br />Mars<br />Jupiter | <sub>Flags</sub><br />0x108<br />0x10C<br />0x110<br />0x114 | <sub>Similar to above, but instead marking which Djinn are Set. If a Djinni is unflagged here, then it is likely in the Recovery Queue and is either Set or in Recovery.|
| <sub>Owned Djinn<br />Venus<br />Mercury<br />Mars<br />Jupiter  | <sub>Totals</sub><br />0x118<br />0x119<br />0x11A<br />0x11B | <sub>Each byte holds the total number of X Element Djinn held by the unit.|
| <sub>Set Djinn<br />Venus<br />Mercury<br />Mars<br />Jupiter  | <sub>Totals</sub><br />0x11C<br />0x11D<br />0x11E<br />0x11F | <sub>Same, but for Djinn that are Set (as opposed to in Standby/Recovery).|
| <sub>??? | 0x120 | <sub>Used by AI for queuing moves, though more research needs to be done to confirm everything it does. Notes from original doc:<br />Only used by enemies? (01=Move has been picked? , 07=The move that was picked , 30=Enemy. Last is used for Dullahan, not sure if any others.) - Is accessed during djinn menus for the player.|
| <sub>[unused] | 0x121 | <sub>Three unused bytes. |
| <sub>Exp Points | 0x124 | <sub>Total Exp earned by the character. |
| <sub>[unused] | 0x128 | <sub>Was an ID value in GS1, but is unused in GS2. |
| <sub>Class | 0x129 | <sub>Class ID. This is important for distinguishing between PCs and Enemies in many routines, though is not the only factor the game uses to do so. |
| <sub>??? | 0x12A | <sub>Alive/Downed condition for enemies, but PCs may use it differently and this needs to be double checked. |
| <sub>Damage Reduction Value | 0x12B | <sub>Has four valid values:<br />`2``1` = 50% Reduction (Defend)<br />`2` = 70% Reduction (Total Defense)<br />`3` = 90% Reduction (Flash)<br />`4` = 100% Block (Haze) |
| <sub>Summon Boosts<br />Venus<br />Mercury<br />Mars<br />Jupiter  | <sub>Elements</sub><br />0x12C<br />0x12D<br />0x12E<br />0x12F | <sub>Each byte holds the unit's current Summon-induced ePower boost.|
| <sub>Equipment Curse | 0x130 | <sub>Has two bit flags:<br />`0x01` = Hindered (causes missed turns, nulled by Cleric's Ring)<br />`0x02` = Equipped (not nulled) |
| <sub>Poison Value | 0x131 | <sub>Has two tiers:<br />`1` = Poison<br />`2` = Deadly Poison<br />Formula causes `{duration x 10}%` HP damage in battle, but out of battle only values 1 and 2 do anything and the formulas are slightly different. |
| <sub>Attack Modifier | 0x132 | <sub>First byte is strength (signed), second is duration. |
| <sub>Defence Modifier | 0x134 | <sub>First byte is strength (signed), second is duration. |
| <sub>Resistance Modifier | 0x136 | <sub>First byte is strength (signed), second is duration. |
| <sub>Delusion Duration | 0x138 | <sub>Reduces standard attack accuracy (rate kicks in after unleash rate check). |
| <sub>Confusion Duration | 0x139 | <sub>Unused Status Effect. Todo: Page documenting it. |
| <sub>Charm Duration | 0x13A | <sub>Unused Status Effect. Todo: Page documenting it. |
| <sub>Stun Duration | 0x13B | <sub>Blocks actions until treated. |
| <sub>Sleep Duration | 0x13C | <sub>Blocks actions until treated. Has a 1/4 chance to end early when getting attacked. |
| <sub>Psy-Seal Duration | 0x13D | <sub>Prevents Psynergy from being used. For PCs, every ability in the window is blocked; for Enemies, only abilities with PP costs and Psy Drain are blocked. |
| <sub>Regenerate Duration | 0x13E | <sub>Formula for restoring HP is `{(Duration + 1) x 10}%`. |
| <sub>Reflect Duration | 0x13F | <sub>Unused Status Effect. Todo: Page documenting it. |
| <sub>Haunt Presence | 0x140 | <sub>1/4 chance to deal 1/4 of damage dealt/healed/etc. back at unit. |
| <sub>Doom Duration | 0x141 | <sub>The unit dies when this runs out. |
| <sub>Crit+ Gear Modifier | 0x142 | <sub>A combined total from equipped gear. Boosts unleash rate at a rate of 1:1, and crit rate at 2:1. |
| <sub>Counterattack "Duration" | 0x143 | <sub>Reflux for PCs, Attack for Enemies/Poseidon; duration is set to 0 at the end of the round. |
| <sub>Kite Duration | 0x144 | <sub>Gives PCs/units an extra action for every round it is active. |
| <sub>Lost Turn "Duration" | 0x145 | <sub>Blocks the unit's next turn. Like Stun/Sleep, but is set to 0 after turn is executed or at the end of the round (whichever happens first). |
| <sub>Agility Modifier | 0x146 | <sub>First byte is strength (signed), second is duration. |
| <sub>Challenged | 0x148 | <sub>PCs can't Flee on infliction (separate from flag), while Enemies "can't run" when flagged. An oversight in the AI doesn't block all Enemy Flee attempts. |
| <sub>[unused] | 0x149 | <sub>One unused byte. |
| <sub>char_ID | 0x14A | <sub>The unit's true ID. Determines a lot of stuff. |
