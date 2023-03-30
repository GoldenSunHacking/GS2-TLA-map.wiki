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
| :--- | :---: | :--- |
| Name  | 0x000 | The unit's name. PCs have an imposed limit of 5 chars, while enemies use the full length. |
| Level | 0x00F | The character's level. Caps a 99 in-game. |
| Base Max HP | 0x010 | The unit's Base HP stat. Boosted by the Power Bread item directly, and scaled by classes/etc. |
| Base Max PP | 0x012 | The unit's Base PP stat. Boosted by the Cookie item directly, and scaled by classes/etc. |
| HP % | 0x014 | What HP percentage the unit has. Appears to be out of 1024 so maybe HP% * 10 (HP permille). |
| PP % | 0x016 | What PP percentage the unit has. Appears to be out of 1024 so maybe HP% * 10 (HP permille). |
| Base Attack | 0x018 | The unit's Base Attack stat. Boosted by the Apple item directly, and scaled by classes/etc. |
| Base Defence | 0x01A | The unit's Base Defence stat. Boosted by the Hard Nut item directly, and scaled by classes/etc. |
| Base Agility | 0x01C | The unit's Base Agility stat. Boosted by the Mint item directly, and scaled by classes/etc. |
| Base Luck | 0x01E | The unit's Base Luck stat. Boosted by the Lucky Pepper item directly, and scaled by classes/etc. |
| Base Turns | 0x01F | The unit's Base Turn count. |
| Base HP Recovery | 0x020 | The unit's Base HP Recovery value. |
| Base PP Recovery | 0x021 | The unit's Base PP Recovery value. |
| Test |
| [unused] | 0x022 | Two unused bytes. |
| Base Venus ePower | 0x024 | Base Venus Elemental Power. Fluctuates with Djinn use, but not directly boosted by summon use. |
| Base Venus eResist | 0x026 | Base Venus Elemental Resistance. Fluctuates with Djinn use, but not directly altered by buffs/debuffs. |
| Base Mercury ePower | 0x028 | Base Mercury Elemental Power. Fluctuates with Djinn use, but not directly boosted by summon use. |
| Base Mercury eResist | 0x02A | Base Mercury Elemental Resistance. Fluctuates with Djinn use, but not directly altered by buffs/debuffs. |
| Base Mars ePower | 0x02C | Base Mars Elemental Power. Fluctuates with Djinn use, but not directly boosted by summon use. |
| Base Mars eResist | 0x02E | Base Mars Elemental Resistance. Fluctuates with Djinn use, but not directly altered by buffs/debuffs. |
| Base Jupiter ePower | 0x030 | Base Jupiter Elemental Power. Fluctuates with Djinn use, but not directly boosted by summon use. |
| Base Jupiter eResist | 0x032 | Base Jupiter Elemental Resistance. Fluctuates with Djinn use, but not directly altered by buffs/debuffs. |
| Max HP | 0x034 | The unit's Max HP. Fluctuates with gear, class changes, etc. |
| Max PP | 0x036 | The unit's Max PP. Fluctuates with gear, class changes, etc. |
| Current HP | 0x038 | The unit's Current HP. Fluctuates with gear, class changes, etc. |
| Current PP | 0x03A | The unit's Current PP. Fluctuates with gear, class changes, etc. |
| Attack | 0x03C | The unit's Attack. Fluctuates with gear, class changes, etc. |
| Defence | 0x03E | The unit's Defence. Fluctuates with gear, class changes, etc. |
| Agility | 0x040 | The unit's Agility. Fluctuates with gear, class changes, etc. |
| Luck | 0x042 | The unit's Luck. Fluctuates with gear, class changes, etc. |
| Turns | 0x043 | The unit's Turn count. Can be adjusted by gear, although the gear attribute that does this is unused. |
| HP Recovery | 0x044 | The unit's HP Recovery value. Can be adjusted by gear. |
| PP Recovery | 0x045 | The unit's PP Recovery value. Can be adjusted by gear. |
| [unused] | 0x046 | Two unused bytes. |
| Venus ePower | 0x048 | Base Venus Elemental Power. Draws from Base Value and can be boosted via summon buffs. |
| Venus eResist | 0x04A | Base Venus Elemental Resistance. Draws from Base Value and can be altered by temporary buffs/debuffs. |
| Mercury ePower | 0x04C | Base Mercury Elemental Power. Draws from Base Value and can be boosted via summon buffs. |
| Mercury eResist | 0x04E | Base Mercury Elemental Resistance. Draws from Base Value and can be altered by temporary buffs/debuffs. |
| Mars ePower | 0x050 | Base Mars Elemental Power. Draws from Base Value and can be boosted via summon buffs. |
| Mars eResist | 0x052 | Base Mars Elemental Resistance. Draws from Base Value and can be altered by temporary buffs/debuffs. |
| Jupiter ePower | 0x054 | Base Jupiter Elemental Power. Draws from Base Value and can be boosted via summon buffs. |
| Jupiter eResist | 0x056 | Base Jupiter Elemental Resistance. Draws from Base Value and can be altered by temporary buffs/debuffs. |
| Psynergy List | 0x058 | This is where up to 32 PC Abilities are held (Enemy abilities are handled differently). Each Psy/ability is stored as a 32-bit value, although IDs are treated as 16-bit values. <br />Abilities make use of bit flags, which are as follows:. <br />`0x3FFF` = Ability ID<br />`0x4000` = Item Ability<br />`0x8000` = Class Ability<br />Any abilities without bit flags 0x4000/0x8000 are Native/Innate abilities, and will not be forgotten. |
| Item List | 0x0D8 | The unit's inventory, which can hold up to 15 items. Each item is stored as a 16-bit value. <br />Items make use of bit flags, which are as follows:. <br />`0x01FF` = Item ID<br />`0x0200` = Item is Equipped<br />`0x0400` = Item is Broken<br />`0xF800` = Item quantity, capped at 30 of a single item. |
| [unused] | 0x0F6 | Two unused bytes. |
| Djinn Ownership<br />Venus<br />Mercury<br />Mars<br />Jupiter | Flags<br />0x0F8<br />0x0FC<br />0x100<br />0x104 | Each element has 20 Djinn, and therefore each element uses 20 bit flags to mark ownership of specific Djinn, occupying a 32-bit space per element. All other flags are unused.|
| Djinn State<br />Venus<br />Mercury<br />Mars<br />Jupiter | Flags<br />0x108<br />0x10C<br />0x110<br />0x114 | Similar to above, but instead marking which Djinn are Set. If a Djinni is unflagged here, then it is likely in the Recovery Queue and is either Set or in Recovery.|
| Owned Djinn<br />Venus<br />Mercury<br />Mars<br />Jupiter  | Totals<br />0x118<br />0x119<br />0x11A<br />0x11B | Each byte holds the total number of X Element Djinn held by the unit.|
| Set Djinn<br />Venus<br />Mercury<br />Mars<br />Jupiter  | Totals<br />0x11C<br />0x11D<br />0x11E<br />0x11F | Same, but for Djinn that are Set (as opposed to in Standby/Recovery).|
| ??? | 0x120 | Used by AI for queuing moves, though more research needs to be done to confirm everything it does. Notes from original doc:<br />Only used by enemies? (01=Move has been picked? , 07=The move that was picked , 30=Enemy. Last is used for Dullahan, not sure if any others.) - Is accessed during djinn menus for the player.|
| [unused] | 0x121 | Three unused bytes. |
| Exp Points | 0x124 | Total Exp earned by the character. |
| [unused] | 0x128 | Was an ID value in GS1, but is unused in GS2. |
| Class | 0x129 | Class ID. This is important for distinguishing between PCs and Enemies in many routines, though is not the only factor the game uses to do so. |
| ??? | 0x12A | Alive/Downed condition for enemies, but PCs may use it differently and this needs to be double checked. |
| Damage Reduction Value | 0x12B | Has four valid values:<br />`2``1` = 50% Reduction (Defend)<br />`2` = 70% Reduction (Total Defense)<br />`3` = 90% Reduction (Flash)<br />`4` = 100% Block (Haze) |
| Summon Boosts<br />Venus<br />Mercury<br />Mars<br />Jupiter  | Elements<br />0x12C<br />0x12D<br />0x12E<br />0x12F | Each byte holds the unit's current Summon-induced ePower boost.|
| Equipment Curse | 0x130 | Has two bit flags:<br />`0x01` = Hindered (causes missed turns, nulled by Cleric's Ring)<br />`0x02` = Equipped (not nulled) |
| Poison Value | 0x131 | Has two tiers:<br />`1` = Poison<br />`2` = Deadly Poison<br />All values cause `{# x 10}%` HP damage in battle, but out of battle only values 1 and 2 do anything and the formulas are slightly different. |
| Attack Modifier | 0x132 | First byte is strength (signed), second is duration. |
| Defence Modifier | 0x134 | First byte is strength (signed), second is duration. |
| Resistance Modifier | 0x136 | First byte is strength (signed), second is duration. |
| Delusion Duration | 0x138 | Reduces standard attack accuracy (rate kicks in after unleash rate check). |
| Confusion Duration | 0x139 | Unused Status Effect. Todo: Page documenting it. |
| Charm Duration | 0x13A | Unused Status Effect. Todo: Page documenting it. |
| Stun Duration | 0x13B | Blocks actions until treated. |
| Sleep Duration | 0x13C | Blocks actions until treated. Has a 1/4 chance to end early when getting attacked. |
| Psy-Seal Duration | 0x13D | Prevents Psynergy from being used. For PCs, every ability in the window is blocked; for Enemies, only abilities with PP costs and Psy Drain are blocked. |
| Regenerate | 0x13E | Formula for restoring HP is `{(Duration + 1) x 10}%`. |
| Reflect Duration | 0x13F | Unused Status Effect. Todo: Page documenting it. |
| Haunt Presence | 0x140 | 1/4 chance to deal 1/4 of damage dealt/healed/etc. back at unit. |
| Doom Duration | 0x141 | The unit dies when this runs out. |
| Crit+ Gear Modifier | 0x142 | A combined total from equipped gear. Boosts unleash rate at a rate of 1:1, and crit rate at 2:1. |
| Counterattack "Duration" | 0x143 | Reflux for PCs, Attack for Enemies/Poseidon; duration is set to 0 at the end of the round. |
| Kite Duration | 0x144 | Gives PCs/units an extra action for every round it is active. |
| Lost Turn "Duration" | 0x145 | Blocks the unit's next turn. Like Stun/Sleep, but wears off after an action is done. |
| Agility Modifier | 0x146 | First byte is strength (signed), second is duration. |
| Challenged | 0x148 | PCs can't Flee on infliction (separate from flag), while Enemies "can't run" when flagged. An oversight in the AI doesn't block all Enemy Flee attempts. |
| [unused] | 0x149 | One unused byte. |
| char_ID | 0x14A | The unit's true ID. Determines a lot of stuff. |

