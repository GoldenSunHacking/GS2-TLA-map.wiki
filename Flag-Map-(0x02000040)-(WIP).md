# 02000040 = Storybook Flag List

## 000 - 1FF = General Data that includes practically everything you could use anywhere in the game (Character/Djinn flags, etc.).
### `000`-`0FF` = Save
 `000`-`007` = PC Acquisition<br>
 `010`-`01C` = Summon Tablet Acquisition<br>

 `020` = GS1:  If on: Field: Young Isaac / Young Garet<br>
 `021` = GS1:  If on: Field: Young Isaac wears Machete; Adult Isaac is transparent. (Battles require wearing the Machete.)<br>
 `022` = Overworld music toggle. 0 = Default, 1 = Reunion, which also disables your ability to transfer data from GS1.<br>
 `02C` = GBA Link<br>
 `02D` = Password<br>
 `02E` = Hard mode<br>
 `02F` = Updated<br>
 `030`-`07F` = Djinn Acquisition: At least one Djinni flag is required to use the Battle Arena.<br>
 `080`-`0DF` = Djinn Encounter; hides Djinn that have not been acquired until the room is reloaded and the flag is cleared (i.e. ran from battle). <br>
###  `100`-`15F` = Misc/Unknowns<br>
 `100` = <br>
 `101` = <br>
 `102` = <br>
 `103` = 07F (?)<br> 
 `104` = <br>
 `105` = <br>
 `106` = <br>
 `107` = Disables normal menus (A/Select, and Start button (A.k.a. Pause menu) screens, but not debug menus; also disables psynergy shortcuts.<br>
 `108` = <br>
 `109` = Set when a map is being returned to without a reload, e.g. when exiting a battle and returning to the previous position. Applies tiles based on 0200294C list. Used with maps that have cyclone bushes. If flag is off during loading a map (not set in map code init), then no tiles get applied/number of entries set to 0.<br>
 `10A` = <br>
 `10B` = <br>
 `10C` = <br>
 `10D` = <br>
 `10E` = <br>
 `10F` = You have a forgeable item when talking to the Forge NPC (item IDs are hard-coded in map code).<br>
 `110`-`113` = Elemental PP Regen (battle): Recovers 4 PP at the end of a round, depending on the character's innate element; Venus, Mercury, Mars, Jupiter, respectively. Cleared when you switch areas.<br>
 `11B` = Music never changes when you switch rooms.<br>
 `11C` = "This places doesn't seem to appear on the map." (Map specific)<br>
 `11D` = ?<br>
 `11E` = "This places doesn't seem to appear on the map." (Is this position-specific/auto-updates?)<br>
 `11F` = [Unknown, but gets refreshed while transitioning rooms.]<br>
 `120`-`12F` = Room transition.<br>
 `120` = Up stairs animation after going through a door.<br>
 `121` = Down stairs animation after going through a door.<br>
 `122` = Fall from ceiling animation after going through a door.<br>
 `123` = Set if current room is town. Related to the Retreat ability, but not what disables Retreat. (Cleared on room change, but set if byte x3 is 2 for a room entry at #080F17A8. "02" disables Retreat.)<br>
 `12F` = Show Area’s name on room entry. ; Seems to be set directly after Area flags are cleared. (x300-3FF); but is soon after unset. (Not sure when, yet.) ASM: #080C9C92<br>
 `13E` = Sanctum Warped (From Start+L on file load)<br>
 `13F` = Sanctum Warped (From corrupt file. (Just second portion corrupt?) When [02000244]!=[02001000] (frame counters))<br>
 `140`-`14F` = Psynergy Use<br>
 `140` = Utility flag: 0=Not Interaction/Not-interaction; 1=Interaction/Non-interaction<br>
 `141` = Utility flag: 0=Non-interaction; 1=Interaction<br>
 `144` = Disables Retreat.<br>
 `146` = <br>
 `147` = Ship Hover?<br>
 `148`-`14F` = When a flag is on, forces a specific hue shift when using a field Psynergy.br>
### 150 - 17F = Debug and Situational Menu Alteration Features.
 `150` = Disable item menu? Always seems to turn itself on when opening a menu though, so flag is not static.<br>
 `15E` = GS1: If Debug mode enabled, will play sound effect 0x87 when 03001810 table is low on FFs (why?).<br>
 `15F` = Disable random battles. (May make it so that when function 080C9FD8 is called, it starts a battle without the counter check. Not sure if game ever uses it this way?)<br>
 `160` = Disable random battles. (Manual reset?)<br>
 `161` = Disable random battles. (Room-based reset)<br>
 `163` = *Requires Debug mode, I think* Disables battle encounters, warps, etc. (You cannot climb up vines, move pillars, etc.) You get free-movement on the world map (Navigating over mountains and oceans.)<br>
 `166` = <br>
 `167` = Boosts Encounters? (Set if one of the party members has an item that boosts encounters.)<br>
 `168` = <br>
 `169` = (Battle related) Turns on for first battle / not sure if ever turns off?<br>
 `16A` = Should be battle related. - Results in freezing, so probably unused?<br>
 `16B` = Should be battle related. - Whether enemies are flipped or not. (facing left or right)<br>
 `16C` = Link Arena Flag - Sets battle theme x4F and is cleared when switching rooms. (0=Battles can have up to 6 enemies? ; 1=Up to 3 enemies?)<br>
 `16D` = *Requires Debug mode, I think* In battle, during the attack sequence, you can press R to destroy all the enemies. Do this with Select pressed and it'll destroy your party.<br>
 `16E` = On battle encounter do djinni tutorial; also end fight without rewards sequence.<br>
 `170` = <br>
 `172` = A line appears between Piers and the other three on the Status screen. (Battle Arena Multiplayer related?)<br>
 `173` = Battle Arena (For stepping in the circle & clearing enemy flags for enemies that don't appear in the arena)<br>
 `174` = Should be battle related. (Enemy Groups related: 0= Returns NEG 2 if any enemy in battle was never defeated; 1=Get average levels for all enemies in battle.)<br>
 `175` = Alternate music during the Echo djinn tutorial. (Set when you hold UP after leaving Daila.)<br>
 `176` = On ship during World Map. (Flag used in music table.)- Sets/clears on room change. (Note: 020004B6 is read.)<br>
 `17C` = "Cannot save here" when trying to save.<br>
 `17D` = "This is no place for that!" when trying to save. (Only if flag 17C is off.)<br>
 `17E` = Link Lobby Flag - "The Pause Menu is not available now." / Can’t use Psynergy. (Cleared when switching rooms.)<br>
 `17F` = GS1: Isaac can run faster. (Hold B.) - Requires Debug Mode ; GS2: Your ship moves faster at Sea of Time.<br>
### 180 - 1FF = Area/Entrance Flags, set when you visit the entrance room of an area. This is used for the World Map Screen (R button on World Map).<br> See Table: 080F1140<br>
## 200-3FF = Volatile Flags; these are context-dependent and reset to 0 when a room/area is reloaded.
### `200`-`2FF` = Room-based flag bank, reset when switching between rooms (currently loaded map).
### `300`-`3FF` = Area-based flag bank, reset when switching between areas (one map within an associated collection).
## 400 - 7FF = First-Done Flags. Very narrow focus, but are used for specific situations.
### `400`-`41F` = Shop flags. Each flag is set when you visit a shop for the first time; prevents artifacts from being added with every repeat visit.<br>
### `420`-`5FF` = Probably unused?<br>
### `600`-`782?` = Enemy flags. These are set on first-kill of an enemy. Each enemy has a flag. (?) I will need to look into this...<br>
### `783?`-`7FF` = Probably unused?<br>

## 800 - ??? = Story Flags (Cutscenes/etc.); The end of this section has not been determined, but it at least goes to around A80.
`800`-`81B` = Isaac and co.'s djinn; these are populated when you get to the screen that you name Isaac on (assumed that they are updated whenever the Update Password feature is used).<br>
`81C` = <br>
`81D` = <br>
`81E` = Purpose?<br>
`81F` = Unused?<br>
`820` = GS1 Event Transfer:<br>
`821` = GS1 Event Transfer:<br>
`822` = GS1 Event Transfer:<br>
`823` = GS1 Event Transfer:<br>
`824` = GS1 Event Transfer:<br>
`825` = GS1 Event Transfer: Vault Thieves<br>
`826` = ? (checked during the Cyclone Chip cutscene in Madra)<br>
`827`-`83F` = Unused?<br>
`840` = 35 – DEKAN01: Dehkan Plateau (Statue moved for shortcut).<br>
`841` = 36 – DEKAN02: Dehkan Plateau (Statue moved for shortcut).<br>
`842` = 21 – KANDO_O: Kandorean Temple (Bush blocking doorway).<br>
`843` = Daila: Talked to northwest NPC<br>
`844` = Idejima: Check yourself for injuries cutscene played.<br>
`845` = <br>
`846` = <br>
`847` = Daila: Talked to Sanctum Healer<br>
`848` = 22 – KANDO_E: Kandorean Temple (Entrance cutscene.)<br>
`849` = 22 – KANDO_E: Kandorean Temple (Lash Pebble cutscene (before))<br>
Note: Allows you to leave through entrance door.<br>
`84A` = 22 – KANDO_E: Kandorean Temple (Lash Pebble cutscene (after)) (Lash Pebble retrieved/so does not show up on msp.)<br>
`84B` = Daila: Alex cutscene played. (Douse Puddles map. Must not have played Madra’s entrance cutscene; must not have Piers.)<br>
`84C` = 25 – KAIJIN03: Shrine of the Sea God (Statue moved for shortcut.)<br>
`84D` = <br>
`84E` = <br>
`84F` = <br>
`850` = 82- AYERES01: Air's Rock: Whirlwind Scene (For treasure)<br>
`851` = 82- AYERES01: Air's Rock: Whirlwind Scene<br>
`852` = 82- AYERES01: Air's Rock: Whirlwind Scene (For treasure)<br>
`853` = 82- AYERES01: Air's Rock: Whirlwind Scene<br>
`854` = 82- AYERES01: Air's Rock: Whirlwind Scene (For treasure)<br>
`855` = 82- AYERES01: Air's Rock: Whirlwind Scene<br>
`856` = 82- AYERES01: Air's Rock: Whirlwind Scene<br>
`857` = 82- AYERES01: Air's Rock: Whirlwind Scene<br>
`858` = 82- AYERES01: Air's Rock: Whirlwind Stone Scene (Passage on wall.)<br>
`859` = <br>
`85A` = <br>
`85B` = <br>
`85C` = <br>
`85D` = <br>
`85E` = <br>
`85F` = 83- AYERES02: Air's Rock: Statue moved<br>
`860` = 83- AYERES02: Air's Rock: Statue moved<br>
`861` = 83- AYERES02: Air's Rock: Statue moved<br>
`862` = 83- AYERES02: Air's Rock: Statue moved<br>
`863` = Idejima: Kraden has joined your party.<br>
`864` = Idejima: Jenna joined your party.<br>
`865` = Idejima: Sheba joined your party.<br>
`866` = <br>
`867` = Idejima: Trying to leave cutscene.<br>
`868` = <br>
`869` = See Kibombo<br>
`86A` = <br>
`86B` = <br>
`86C` = 35 – DEKAN01: Dehkan Plateau (Cannon (Djinni) escaping cutscene 1).<br>
`86D` = 35 – DEKAN01: Dehkan Plateau (Cannon (Djinni) escaping cutscene 2).<br>
`86E` = 36 – DEKAN02: Dehkan Plateau (Cannon (Djinni) escaping cutscene 3).<br>
`86F` = 36 – DEKAN02: Dehkan Plateau (Cannon (Djinni) escaping cutscene 4).<br>
`870` = 36 – DEKAN02: Dehkan Plateau (Cannon (Djinni) escaping cutscene 5).<br>
`871` = 38 – DJ_DKN01: Dehkan Plateau (Cannon (Djinni) escaping cutscene 6).<br>
`872` = 23 – KAIJIN01: Shrine of the Sea God (Riki and Tavi 1)(Cannon escaping cutscene 2).<br>
`873` = Set after throwing the rope for Tavi/Riki cutscene ; Daila flooded (0) ; Daila cleaned up (1)(Cannon escaping cutscene 2).<br>
`874` = 25 – KAIJIN03: Shrine of the Sea God (Breath (Djinni) escaping cutscene 1).<br>
`875` = 25 – KAIJIN03: Shrine of the Sea God (Breath (Djinni) escaping cutscene 2).<br>
`876` = 27 – KAIJIN05: Shrine of the Sea God (Breath (Djinni) escaping cutscene 3) (When under bridge).<br>
`877` = 27 – KAIJIN05: Shrine of the Sea God (Breath (Djinni) escaping cutscene 4) (When on bridge).<br>
`878` = 38 – DJ_DKN01: Dehkan Plateau (Retrieved Pound Cube.)<br>
`879` = 84- AYERES03: Air's Rock: Statue moved.<br>
`87A` = 84- AYERES03: Air's Rock: Whirlwind Stone Scene (Passage on wall.)<br>
`87B` = 84- AYERES03: Air's Rock: Whirlwind Stone Scene (Passage in ground.)<br>
`87C` = 27 – KAIJIN05: Shrine of the Sea God (Breath (Djinni) escaping cutscene 5).<br>
`87D` = <br>
`87E` = <br>
`87F` = <br>
`880` = <br>
`881` = <br>
`882` = <br>
`883` = <br>
`884` = <br>
`885` = <br>
`886` = <br>
`887` = 83- AYERES02: Air's Rock: Statue moved<br>
`889` = Yampi Desert (70:4): King Scorpion running under sand 1.<br>
`889` = Yampi Desert (71:1): King Scorpion running under sand 2.<br>
`88A` = Yampi Desert (71:3): King Scorpion running under sand 3.<br>
`88B` = Yampi Desert (71:3): King Scorpion ready for battle.<br>
`88C` = Yampi Desert (71:3): King Scorpion defeated.<br>
`890` = 4 – V_ENT: Venus Lighthouse (Soldiers cutscene.)<br>
`891` = 4 – V_ENT: Venus Lighthouse (Birds cutscene. Entering)<br>
`892` = 4 – V_ENT: Venus Lighthouse (Birds cutscene. Exiting)<br>
`893` = 4 – V_ENT: Venus Lighthouse (Ruffian 1)<br>
`894` = 6 – SHR_M14: Suhalla Gate (Ruffian 2)<br>
`895` = 7 – SHR_M23: Suhalla Gate (Ruffian 3, 4, 5)<br>
`896` = 8 – SHR_M56: Suhalla Gate (Punch Ant)<br>
`897` = 86- AR_IN02: Air's Rock: Statue moved (east)<br>
`898` = 86- AR_IN02: Air's Rock: Statue moved (west)<br>
`899` = 86- AR_IN02: Air's Rock: Whirlwind Stone Scene<br>
`89A` = 85- AR_IN01: Air's Rock: Whirlwind Stone Scene<br>
`89B` = ?<br>
`89C` = ?<br>
`89D` = ?<br>
`89E` = ?<br>
`89F` = 86- AR_IN02: Air's Rock: Visited inside.<br>

Eastern Alhafra<br>
`8A0` = East crate moved into water<br>
`8A1` = West crate moved into water<br>
`8A2` = Pound pillar<br>
`8A3` = Lash rope<br>
`8A4` = West cog moved into water<br>
`8A5` = East cog moved into water<br>
`8A6` = Log pushed into water<br>
`8A7` = Burst rock - Isaac, the Pirate King! (96:25) (Cutscene can be done.) - Guards disappear from in front of castle until Briggs escapes.<br>
`8A8` = <br>
`8A9` = <br>
`8AA` = <br>
`8AB` = 45- MDROOM01: Madra: Piers freed from jail (Set after defeating Briggs, also drains puddles in Alhafra).<br>
`8AC` = <br>
`8AD` = <br>
`8AE` = <br>
`8AF` = <br>


`8C0` = <br>
`8C1` = <br> 
`8C2` = <br>
`8C3` = <br>
`8C4` = <br>
`8C5` = <br>
`8C6` = <br>
`8C7` = Shrine of the Sea God: Obtained Right Prong. (Trident piece.)<br>
`8C8` = Madra Catacombs - Pillar moved in place (47:3)<br>
`8C9` = Madra Catacombs - Door opened (52:1)<br>
`8CA` = Madra Catacombs - Pillar moved (47:5)<br>
`8CB` = <br>
`8CC` = <br>
`8CD` = Gabomba Statue…<br>
`8CE` = <br>
`8CF` = <br>
`8D0` = <br>
`8D1` = Air's Rock (Inside; Statue moved 2 units south.)<br>
`8D2` = <br>
`8D3` = <br>
`8D4` = 89- AR_IN05: Air's Rock: Sheba learned Reveal.<br>

`8D5` = Magma Rock Shortcut pillar moved (Entrance map, near top)<br>
`8D6` = Magma Rock Shortcut pillar moved (Near entrance)<br>
`8D7` = Magma Rock Shortcut pillar moved (224:3)<br>
`8D8` = Magma Rock Shortcut pillar moved (224:7)<br>
`8D9` = Magma Rock Shortcut pillar moved (224:9)<br>
`8DA` = Magma Rock Shortcut pillar moved (224:14)<br>
`8DB` = Magma Rock Shortcut pillar moved (224:14) Further down.<br>
`8DC = <br>
`8DD` = Poseidon Cutscene<br>
`8DE` = Ship acquired.<br>
`8DF` = Ship has wings.<br>

`8E0` = <br>
`8E1` = <br>
`8E2` = <br>
`8E3` = <br>
`8E4` = <br>
`8E5` = <br>
`8E6` = <br>
`8E7` = <br>
`8E8` = <br>
`8E9` = <br>
`8EA` = <br>
`8EB` = <br>
`8EC` = <br>
`8ED` = <br>
`8EE` = <br>
`8EF` = Kibombo overworld darkness?<br>

`8F0` = 68- YANPI02: Yampi Desert: NPC Group Cutscene.<br>
`8F1` = See Kibombo<br>
`8F2` = See Kibombo<br>
`8F3` = See Kibombo<br>
`8F4` = ? (Got Piers Flag #1)<br>
`8F5` = <br>
`8F6` = Gabomba Statue: Puzzle Explanation at top. (121:1)<br>
`8F7` = <br>
`8F8` = <br>
`8F9` = <br>
`8FA` = <br>
`8FB` = <br>
`8FC` = <br>
`8FD` = <br>
`8FE` = <br>
`8FF` = 44- OTMP0005: Madra: Karst's appearance. (When is this set?)<br>

`900` = <br>
`901` = <br>
`902` = <br>
`903` = Isaac, the Pirate King! (Alhafra) (96:25) (Cutscene done.)<br>
`904` = <br>
`905` = Eastern Alhafra - Burst boulder destroyed<br>
`906` = <br>
`907` = Ship Docked - Warp back to Lemuria Dock when exiting boat cabin; If `9B4` is on, destination is Atteka Inlet; if both off, East Indra Shore).<br>
`908` = <br>
`909` = <br>

Northern Reaches<br>
`90A` = May represent having gotten the cannon from Loho.<br>
`90B` = <br>
`90C` = Glacier spotted cutscene.<br>
`90D` = About to fire at Glacier cutscene. (But can be backed out of.) <br>
`90E` = Magma ball used on glacier. (268:4)<br>

`90F` = (Spoke to guards in front of Alhafra Palace - Briggs escaped dialogue.)<br>
`910` = 44- OTMP0005: Madra: Entrance cutscene<br>
`911` = 45- MDROOM01: Madra: Piers in jail cutscene.<br>
`912` = ?<br>
`913` = 44- OTMP0005: Madra: After exiting jail house from jail scene. Permission to cross drawbridge into Osenia.<br>
`914` = <br>
`915` = <br>
`916` = 53- OSE_ST: Madra Drawbridge: Cutscene with bridge guards has been seen.<br>
`917` = <br>
`918` = Cyclone Chip Received<br>
`919` = ? (Set in Garoh)<br>
`91A` = ?<br>
`91B` = Night to Daytime (After Maha Night cutscene)<br>
`91C` = ?<br>
`91D` = 63- POPEE5: Garoh: Werewolf child runs away cutscene<br>
`91E` = 63- POPEE5: Garoh: Werewolf Maha cutscene. (Night)<br>
`91F` = 63- POPEE5: Garoh: Werewolf Maha cutscene. (Day)<br>

`920` = <br>
`921` = <br>
`922` = <br>
`923` = <br>
`924` = <br>
`925` = <br>
`926` = <br>
`927` = Serpent defeated (used to control Serpent room state)<br>
`928` = <br>
`929` = <br>
`92A` = <br>
`92B` = <br>
`92C` = <br>
`92D` = <br>
`92E` = Piers in party (nighttime Kibombo)<br>
`92F` = Piers waiting (nighttime Kibombo)<br>

Lemurian Ship - Aqua Jellies; Post-Fight Puddle Spawning<br>
`930` = (40:3)<br>
`931` = (40:5)<br>
`932` = (under bridge) (40:25)<br>
`933` = (left most) (40:25)<br>
`934` = (bottom left) (40:25)<br>
`935` = (center/middle) (40:25)<br>
`936` = (right middle) (40:25)<br>
`937` = (bottom right) (40:25)<br>
`938` = (40:29)<br>
`939` = (40:29)<br>
`93A` = ?<br>
`93B` = (40:29)<br>
`93C` = (40:29)<br>
`93D` = ? (Not sure if used?)<br>
`93E` = ?<br>
`93F` = Aquahydra defeated (Lemurian Ship boss) (41:2)<br>

Tundaria Tower<br>
`942` = Parch used on left lake (207:2)<br>
`943` = Parch used on right lake (207:2)<br>
`944` = Broke cracked ice (Center prong) (207:11)<br>
`945` = Picked up Center Prong (207:11)<br>
`946` = Moved pillar (211:2)<br>
`947` = Moved pillar (211:2)<br>
`948` = Use Burst on wall (212:2)<br>
`949` = Got Burst Brooch from Tundaria Tower<br>
`94A` = <br>
`94B` = Used Burst on ice wall (211:5)<br>

Shaman Village<br>
`94C` = Shaman Village - Sheba uses Whirlwind on Whirlwind stone making sand disappear - onward to Trial Road.<br>
`94D` = Shaman Village - You can enter tents now.<br>
`94E` = <br>
`94F` = Trying to go in Moapa’s house causes cutscene instead.<br>

`950` = <br>
`951` = <br>
`952` = <br>
`953` = <br>
`954` = <br>
`955` = <br>
`956` = <br>
`957` = <br>
`958` = <br>
`959` = <br>

Aqua Rock<br>
`95A` = Pillar moved in place (160:1)<br>
`95B` = Pillar moved in place (160:3)<br>
`95C` = Pillar moved in place (161:4)<br>
`95D` = Aquarius Stone used on Pedastal (162:4)<br>
`95E` = Causes the man to comment on the Douse stone in Apojii (Gets turned off after)<br>
`95F` = Douse used on the stone in Apojii<br>

`960` = <br>
`961` = <br>
`962` = <br>
`963` = <br>
`964` = Curscene right before Lemuria Palace.<br>
`965` = <br>
`966` = <br>
`967` = <br>
`968` = <br>
`969` = <br>
`96A` = <br>
`96B` = If on and leaving Lemuria, cutscene plays while ship sails out. (Flag also turned off.)<br>
`96C` = <br>
`96D` = <br>
`96E` = <br>
`96F` = <br>

`970` = <br>
`971` = <br>
`972` = <br>
`973` = <br>
`974` = Champa: Agreed with Obaba to leave<br>
`975` = Champa: 1 prong given<br>
`976` = Champa: 2 prongs given<br>
`977` = Champa: 3 prongs given<br>
`978` = <br>
`979` = <br>
`97A` = <br>
`97B` = <br>
`97C` = <br>
`97D` = <br>
`97E` = Avimander defeated<br>
`97F` = Champa: Triggers Avimander boss battle<br>

`980` = <br>
`981` = Madra: Cutscene inside mayor’s house with family before stepping outside<br>
`982` = Lemurian Ship (Allows access to final room.)<br>
`983` = Lemurian Ship (Final room cutscene.) <br>
`984` = <br>
`985` = 43 – REM_SHIP01: East Indra Shore (Lemurian Ship cutscene where Piers opens the door.)<br>
`986` =<br>
`987` =<br>
`988` = <br>
`989` = Madra: Cyclone Chip is in jar (if inventory is full); flag is set when cutscene with mayor’s family finishes, but before stepping outside<br>
`98A` = <br>
`98B` = <br>
`98C` = <br>
`98D` = <br>
`98E` = Madra: Cutscene where the mayor gives the Cyclone Chip<br>
`98F` = <br>

Ankohl Ruins<br>
`990` = Whirlwind vines removed (Reveals doorway) (189:3)<br>
`991` = Whirlwind vines removed (Reveals doorway) (189:4)<br>
`992` = Whirlwind vines removed (189:2)<br>
`993` = Whirlwind vines removed (Reveals doorway) (189:2)<br>
`994` = Whirlwind vines removed (189:2)<br>
`995` = Whirlwind vines removed (189:22)<br>
`996` = Whirlwind vines removed (Reveals doorway) (189:29)<br>
`997` = Whirlwind vines removed (189:7)<br>
`998` = Whirlwind vines removed (189:7)<br>
`999` = Whirlwind vines removed (189:9)<br>
`99A` = Whirlwind vines removed (Reveals doorway/stairs) (189:33)<br>
`99B` = Whirlwind vines removed (189:8)<br>
`99C` = Whirlwind vines removed (189:8)<br>
`99D` = Whirlwind vines removed (189:32)<br>
`99E` = Whirlwind vines removed (Reveals doorway) (190:11)<br>
`99F` = Whirlwind vines removed (190:11)<br>
`9A0` = Whirlwind vines removed (190:10)<br>
`9A1` = Whirlwind vines removed (192:4)<br>
`9A2` = Whirlwind vines removed (Reveals doorway) (192:5)<br>
`9A3` = Whirlwind vines removed (Reveals doorway) (192:6)<br>
`9A4` = Whirlwind vines removed (192:6)<br>
`9A5` = Whirlwind vines removed (192:11)<br>
`9A6` = Whirlwind vines removed (192:11)<br>
`9A7` = Whirlwind vines removed (Reveals doorway) (192:11)<br>

Shaman Village Cave<br>
`9A8` = Moved shortcut pillar in place. (240:8)<br>
`9A9` = Whirlwind Vine (240:2)<br>
`9AA` = <br>

`9AB` = Talked with Susa outside Gaia Rock<br>
`9AC` = Susa tried to attack Serpent<br>
`9AD` = <br>
`9AE` = Piers obtained Parch from Aqua Rock<br>

`9B4` = 234 – ATK_IRIE: Atteka Inlet (Set on room entry); Lemurian Ship and wings. - So you warp back here when exiting ship cabin.<br>

`9BA` = Felix learns Sand at Gaia Rock<br>
`9BB` = Star Magician defeated<br>

Prox<br>
`9C0` = “Parents are gone” cutscene (271:4, executed at top of stairs to the right.)
`9C1` = Waiting for Agatio at north end of town.
`9C2` = Plan for Felix and co. to light the lighthouse cutscene. (Further north/before exiting Prox)

(Not sure if Prox flags or not?)<br>
`9C3` = (Not sure if used?)<br>
`9C4` = ?<br>
`9C5` = ? (I know if this is on/then the ending events at bottom of Prox can be executed.)<br>

`9C6` = Ankhol Ruins - Shortcut pillar moved (for Sand) (189:30)<br>
`9C7` = Ankhol Ruins - Shortcut pillar moved (for Sand) (191:5) - Well, not shortcut, but opens to a chest.<br>
`9C8` = Ankhol Ruins - Shortcut pillar moved (climbing vine) (192:13)<br>
`9C9` = Ankhol Ruins - Shortcut pillar moved (climbing vine) (192:8)<br>
`9CA` = Ankhol Ruins - Shortcut pillar moved (for Sand) (192:6)<br>
`9CB` = Ankhol Ruins - Shortcut pillar moved (for Sand) (193:6)<br>
`9CC` = (Not sure if used?)<br>

`9CD` = <br>
`9CE` = <br>
`9CF` = <br>
`9D0` = Reunion<br>
`9D1` = <br>

Ankohl Ruins - Statue piece removed from statue head<br>
`9D2` = #1<br>
`9D3` = #2<br>
`9D4` = #3<br>
`9D5` = ? (Unknown, but could be 0 since #4 is removed from head by default?)<br>
`9D6` = #5<br>
`9D7` = #6<br>
`9D8` = #7<br>
`9D9` = Left piece put in statue head (192:14)<br>
`9DA` = Right piece put in statue head (192:15)<br>
`9DB` = Right piece dropped from above floor (193:4 to 192:15)<br>
`9DC` = Left piece put in statue head (190:17)<br>
`9DD` = Right piece put in statue head (191:4)<br>
`9DE` = <br>
`9DF` = <br>

`9E0` = Trial Road tutorial cutscene played for first time.<br>
`9E1` = Gate disappears to Trial Road. (After going to Moapa’s house/showing Shaman’s Rod)<br>
`9E2` = <br>
`9E3` = <br>
`9E4` = (??? But should be for inside Lemurian Ship?)<br>
`9E5` = <br>
`9E6` = <br>
`9E7` = <br>
`9E8` = <br>
`9E9` = <br>
`9EA` = Statue moved flag - Used Move on a pillar in Kibombo that causes Piers to join party. (114:5)<br>
`9EB` = <br>
`9EC` = <br>
`9ED` = Shaman Village: Told Moapa (who is in his house after beating him) your names. (PC4-PC7)<br>
`9EE` = <br>
`9EF` = Madra Catacombs - Pillar with vine moved in place. (47:3)<br>

Inner(?) Magma Rock<br>
`9F0` = Yellow-topped block moved in place to form path to other side - Uterus Room (227:5)<br>
`9F1` = <br>
`9F2` = Yellow-topped block moved in place (229:11) <br>
`9F3` = Yellow-topped block moved in place (229:11) <br>
`9F4` = Yellow-topped block moved in place (229:11) <br>
`9F5` = Yellow-topped block moved in place (231:5)<br>
`9F6` = Yellow-topped block moved in place (231:17)<br>
`9F7` = Yellow-topped block moved in place (232:10)<br>
`9F8` = Red rock blazing - Magama ball (232:5)<br>
`9F9` = Blue rock - Magma ball retrieved (232:5)<br>
`9FA` = Jenna learns Blaze at Magma Rock<br>
`9FB` = <br>
`9FC` = <br>
`9FD` = <br>
`9FE` = Shaman Village: If on, Moapa appears in his house. (Moapa defeated?)<br>
`9FF` = <br>

`A0A` = Jupiter Lighthouse Left Archer Statue<br>
`A0B` = Jupiter Lighthouse Right Archer Statue (toggling these alone won’t enable Isaac cutscenes)<br>

`A1F` = Both Archer Statues activated (enables Isaac cutscenes)<br>

`A20` = Daila: Obtained Sea God’s Tear (12:1)<br>
`A21` = Lighthouse lit (enables reunion)<br>
`A22` = Alex Warps in (turned off when A23 is turned on)<br>
`A23` = Isaac is defeated<br>
`A24` = Garet & Mia fall cutscene (turned off when A23 is turned on) <br>
`A25` = Related to Alex??? (turned on when Alex appears and stays on, but toggling does nothing)<br>

Mars Lighthouse<br>
`A2E` = “Scale the Heavens” cutscene (287:2, cutscene on the stairs)<br>
`A2F` = <br>
`A30` = Mars Lighthouse activated<br>
`A31` = “The Heavens Await” cutscene. (287:2 entrance cutscene)<br>
`A32` = NE Mars Peek (Venus) (296:1)<br>
`A33` = SW Mars Peek (Mercury) (296:2)<br>
`A34` = SE Mars Peek (Mars) (296:3)<br>
`A35` = NW Mars Peek (Jupiter) (296:4)<br>
`A36` = ?<br>
`A37` = ?<br>
`A38` = Shortcut Statue (295:6, go southeast) - Venus area<br>
`A39` = ? (Likely not Mars LH related)<br>
`A3A` = ?<br>
`A3B` = ?<br>

`A3D` = ? (Not raining in Prox.)<br>
`A3E` = Ice gone (280:3)<br>
`A3F` = Giant ice gone (281:7)<br>

`A42` = Mini-dragon lights a flame on the (torch?) (292:2) - Mars area<br>
`A43` = Dragon statue blasts fireball at wall/forms a crack. (Cracked wall can be seen at 292:1) - Mars area<br>
`A44` = Burst left wall (292:1)<br>
`A45` = Burst right wall (292:1)<br>
`A46` = Burst center wall (292:1) (Flag 0xA43 required.)<br>
`A47` = Dragon statue blasts fireball in first inside room. (281:3/4)<br>

`A4B` = Agatio/Karst dragons defeated<br>


`A50`-`A75` = ???<br>
`A76` = GS1 bandits scene outside Madra<br>
`A77` = <br>
`A78` = Winged Ship's First Flight/Sheba Closure Scene<br>
`A79`-`A7F` = ???<br>

Anemos Inner Sanctum flags.<br>
`A80` = Shortcut Statue 2 (304:2, or 304:3 if moving statue.)<br>
`A81` = Shortcut Statue 1 (304:7)<br>
`A82` = Shortcut Statue 3 (305:6, go left)<br>
`A83` = Statue (Statue near 305:15, button near 305:13)<br>
`A84` = Statue Mount (East) (305:12)<br>
`A85` = Statue Mount (South) (305:12)<br>
`A86` = Statue (306:5)<br>
`A87` = All Earth Djinn (303:99)<br>
`A88` = All Mercury Djinn (303:99)<br>
`A89` = All Mars Djinn (303:99)<br>
`A8A` = All Jupiter Djinn (303:99)<br>
`A8B` = Djinn Door Unlocked (303:99)<br>
`A8C` = Summon Tablet: Charon (Event on stairs before obtaining it.)<br>
`A8D` = Unused?<br>
`A8E` = ?<br>
`A8F` = 32- AR_IN08: Air's Rock: Statue moved (Statue seen from 92:1)<br>

`A9F` = Dullahan defeated (Anemos Inner Sanctum)<br>

`AA1` = Quest: Milk given to dog for Li’l Turtle<br>
`AA2` = Quest: Reunited penguins and received Pretty Stone<br>
`AA3` = Quest: Red Cloth given to cow for Milk<br>
`AA4` = Quest: Pretty Stone given to bird for Red Cloth. (This affects mind read dialogue.)<br>

## E00 - FFF = Treasure Flags
Note: Section [likely] originally started at `F00`, but expanded because more flags were needed.<br>
Treasure Table Guide (tab 1 documents flags): [[GS2] Treasure Guide](https://docs.google.com/spreadsheets/d/1EKXMqMQfUCYCyzJ0txRCe_hCIcjYYzmWvI54gljTNr0/edit?usp=sharing)<br>

`E00` = Orihalcon (282:2)<br>
`E01` = Valkyrie Mail (284:7)<br>
`E02` = Sol Blade (285:1)<br>
`E03` = Psy Crystal (294:14)<br>
`E04` = <br>
`E05` = Dark Matter (306:2)<br>
`E06` = <br>
`E41` = Unknown<br>
`E50`-`E5F` = World Map Equipment Or Hidden Items?<br>
`E5B` = Rusty Axe (Captain's Axe) SE of Lemuria<br>
`E5C` = Rusty Mace (Hagbone Mace) NE of Izumo<br>
`E5D` = Rusty Sword (Pirate's Sabre) E of Tundaria Tower<br>
`E5E` = Rusty Staff (Goblin's Rod) W of Kalt Island by waterfall.<br>
`E5F` = Rusty Sword (Soul Brand) Western seas; surrounded by rocks.  Ship w/ wings required.<br>
`E70` - E78 = Mimics<br>
`F00` - FFF = Treasure flags.<br>
`F00` = 5 – VT001: Venus Lighthouse (Herb)<br>
`F07` = 34 - DEKAN00: Dehkan Plateau ; Full Metal Vest<br>
`F08` = 34 - DEKAN00: Dehkan Plateau ; Elixer<br>
`F09` = 37 – DJ_DKN00: Dehkan Plateau ; Mint<br>
`F0A` = 35 – DEKAN01: Dehkan Plateau ; Themis’ Axe<br>
`F0B` = 36 – DEKAN02: Dehkan Plateau ; Nut<br>



`F13` = Apple (Madra Catacombs) (47:5, near rope coil.)<br>
`F14` = Lucky Medal (Madra Catacombs) (50:1)<br>
`F15` = Ruin Key (Requires 0x8CC/Tremor) (Madra Catacombs) (50:15)<br>
`F16` = Tremor Bit (Madra Catacombs) (52:2)<br>

`F24` = Apple (Alhafra Inn, 2nd floor, jar) (96:25)<br>

`F32` = Smoke Bomb (Air's Rock) (82:1, chest seen on screen)<br>
`F33` = Cookie (Air's Rock) (82:?)<br>
`F34` = Storm Brand (Air's Rock) (82:?)<br>

`F5D` = Apple (Requires Catch) (Kalt Island) (219:1)<br>

`F75` = Apple (Gaia Rock) (176:1)<br>

`F80` = 196 – ANGKOR_T: Ankohl Ruins ; Left Prong<br>

`F94` = Cookie (East Indra Shore, box) (43:2)<br>

`F98` = Cookie (Taopo Swamp) (143:3)<br>
`FC2` = 218 - HESDJ: Hesperia Settlement (2) ; Coins<br>

(Treasure Isle)
`FCD` = 161 coins (298:3)<br>
`FCE` = Lucky Medal (298:3)<br>
`FCF` = Empty<br>
`FD0` = Empty<br>
`FD1` = Empty<br>
`FD2` = Empty<br>
(299:0)<br>
`FD3` = Empty<br>
`FD4` = Empty<br>
`FD5` = Empty<br>
`FD6` = Empty<br>
`FD7` = Empty<br>
`FD8` = Empty<br>
`FD9` = 911 coins<br>
`FDA` = Psy Crystal<br>
`FDB` = Cookie<br>
`FDC` = Sylph Feather<br>
`FDD` = Rusty Axe<br>
`FDE` = Star Dust<br>
`FDF` = Jester's Armlet (300:1)<br>
`FE0` = Fire Brand (301:6, on screen)<br>
`FE1` = Iris Robe (301:4, on screen)<br>

`FE8` = Blue key (Jupiter Lighthouse; 261:13)<br>

`FFA` = Cookie (Prox) (270:1) Jar in front of Inn.<br>

`FFD` = Apple (Mars Lighthouse) (279:1)<br>
