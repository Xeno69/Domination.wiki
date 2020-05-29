**Domination** has quite a lot of params a logged in admin can change. If a database is used those params can also be changed in the dom_params2 database table (_using a database always overrides changes an admin may have made_). Or if someone wants to modify the mission they can also be changed in description.ext inside the mission root folder (again, if a database is used the database params values will override description.ext values).

***

**Available params (first description.ext/database, second server lobby):**
#### **d_MainTargets_num / Main Targets**
    Default: Complete, ordered (-1 in description.ext)
    Number of main targets that will be played. Number depends on the island used
    Complete, ordered means all targets will be used in proper sequence
#### **d_TimeOfDay / Time of day**
    Default: 7
    Mission start time, available 00:00 - 23:00, 1 hour steps
#### **d_with_targetselect / Players can select next main target:**
    Default: 0, (Yes, enabled; 1 or No to disable it)
    Players can select the next main target by map click
#### **d_with_targetselect_count / Players can select from available targets:**
    Default: 4
    Number of main targets players can select next target, Entire map/-1 for all targets
#### **d_MissionType / Mission Type:**
    Default: 0
    Available options:
    - Default Mission Type (0), means main targets and side missions can be played
    - Main Targets Only (1), only main targets will spawn
    - Side Missions Only (2), only side missions will show up
#### **d_with_ranked / Ranked:**
    Default: 1 (No, disabled; 0 or Yes to enable it)
    If ranked mode is enabled then players need a specific rank to have access to better weapons, to fly attack planes and choppers. Calling in for example CAS costs score and so on
#### **d_sm_dorandom / Random side missions:**
    Default: 0 (Yes, enabled; 1 or No to disable it)
    If disabled the order of side missions is always the same
#### **d_bonus_vec_type / Bonus vehicles:**
    Default: 0
    Available options:
    - Normal (0)
    - No sidemission bonus vehicles (1)
    - No main target bonus vehicles (2)
    - No bonus vehicles at all (3)
#### **d_ao_check_for_ai / Seize condition for main target:**
    Attention: Only for the coop and not for the TT versions
    Default: 1
    Available options:
    - All camps captured and radio tower destroyed (0)
    - Low number of AI units, all camps captured and radio tower destroyed (1)
    - Low number of AI units and radio tower destroyed (2)
#### **d_mt_respawngroups / Respawn main target enemy AI groups as reinforcements:**
    Default: 0 (Yes, enabled; 1 or No to disable it)
#### **d_weather / Internal weather system:**
    Default: 0 (Yes, enabled; 1 or No to disable it)
#### **d_enable_fog / Enable fog (internal weather system):**
    Default: 0 (Yes, enables; 1 or No to disable it)
    A3 new fog system
#### **d_WithWinterWeather / With winter weather:**
    Default: 1 (No, disabled; 0 or Yes to enable it)
    If enabled (0) it adds some winter weather elemnts like different environment coloring and snow
#### **d_withsandstorm / With sandstorm:**
    Default: 0 (Yes, enabled; 1 or No to disable it)
    Enabled on islands where it makes sense, like Altis for example
#### **d_MaxNumAmmoboxes/ Max. number ammo boxes:**
    Default: 10
    Maximum number of ammo boxes which can be dropped from vehicles (loaded from ammo point at base)
    Available values are 10, 20 and 30
#### **d_max_truck_cargo / Engineer truck cargo capacity:**
    Default: 6
    Maximum number of static weapons an engineer can load into an engineer truck
    Available values are 1, 3, 6, 9, 12 and 16
#### **d_no_faks / Remove Fist Aid Kits:**
    Default: 1 (No, disabled; 0 or Yes to remove FAKs)
    Removes first aid kits, makes only sense when using it in combination with FAK revive
#### **d_timemultiplier / Time Multiplier (1 real second = x ingame seconds):**
    Default: 1 (disabled)
    If a value bigger than 1 is used time will run faster
    Available values are 1, 6, 12, 30, 45, 60, 90 and 120
#### **d_with_dynsim / Dynamic Simulation:**
    Default: 0 (Yes, enabled; 1 or No to disable it)
    If enabled the mission uses the game internal [Dynamic Simulation](https://community.bistudio.com/wiki/Arma_3_Dynamic_Simulation)
#### **d_with_bis_dynamicgroups / With BIS Dynamic Groups (Squad Mgmt):**
    Default: 0 (Yes, enabled; 1 or No to disable it)
    If enabled the mission uses BIs [Dynamic Groups management dialog](https://community.bistudio.com/wiki/Arma_3_Dynamic_Groups)
    It's available in the mission via Status Dialog (hold U-key to access the mission Status Dialog)
#### **d_arsenal_mod / Use only mod weapons in [Virtual Arsenal](https://community.bistudio.com/wiki/Arma_3_Arsenal):**
    Default: 0 (Yes, enabled; 1 or No to disable it)
    If enabled and you use a [CUP version](https://github.com/Xeno69/Domination/wiki/Versions-and-needed-mods-addons#CUP) of the mission then only CUP weapons will show up in Virtual Arsenal
#### **d_no_mortar_ar / Mortar bag packs in [Virtual Arsenal](https://community.bistudio.com/wiki/Arma_3_Arsenal):**
    Default: 1 (No, mortar bags; 0 or Yes to add them again)
    If set to 1/No then no mortar bags will be added to [Virtual Arsenal](https://community.bistudio.com/wiki/Arma_3_Arsenal) (0 to make mortars show again)
#### **d_with_base_sabotage / With base sabotage:**
    Default: 1 (No)
    If set to 0 (Yes) then every now and then a group of elite soldiers will drop over your base and try to sabotage you
#### **d_house_patrol / With enemy AI house patrol at main targets:**
    Default: 0 (Yes, enabled; 1 or No to disable it)
#### **d_pylon_lodout / Pylon loadout enabled:**
    Default: 0 (Yes, enabled; 1 or No to disable it)
    If enabled players will be able to change they [pylon loadout](https://community.bistudio.com/wiki/Arma_3_Vehicle_Loadouts) when they enter a vehicle (available via hold action menu on base)
#### **d_pylon_noclust / Remove cluster ammo from pylon loadout**
    Default: 0 (Yes, enabled; 1 or No to add cluster bombs again)
    Removes cluster bombs from pylon loadout if enabled because they cause too much lag in MP
#### **d_without_sm_bonus / Without sidemission bonus vehicles:**
    Default: 1 (No, disabled; 0 or Yes for no bonus vecs)
    If enabled no side mission bonus vehicle spawns if a side mission is resolved (see [Malden NBV version](https://github.com/Xeno69/Domination/wiki/Versions-and-needed-mods-addons#NBV) )</br>
#### **d_with_minefield / With minefield at main targets:**
    Default: 0 (Yes, enabled; 1 or No to disable minefields)
    Sometimes spawns a random minefield at main targets if enabled
#### **d_va_percentage / Limit Virtual Arsenal ammo box access too 1000**
    Default: 0 (Yes, enabled; 1 or No for no limit)
    If enabled players can only access a dropped ammo box about 1000 times before it gets deleted
#### **d_InitialViewDistance / Initial Viewdistance:**
    Default: 1600 (meter)
    Inital client viewdistance, available are (in meter) 1000, 1600, 2000, 3000, 3500, 4000, 4500 and 5000
#### **d_MaxViewDistance / Maximum Viewdistance:**
    Default: 5000 (meter)
    Maximum viewdistance a client can select via Status Dialog. Available are (in meter) 2000, 3000, 4000, 5000, 6000, 7000, 8000, 9000 and 10000
#### **d_ViewdistanceChange / Viewdistance changable:**
    Default: 0 (Yes, enabled; 1 or No for no vd change)
    If disabled players can not change their client viewdistance
#### **d_GrasAtStart / Grass:**
    Default: 0 (Yes, enabled; 1 or No to disable it)
    If disabled then no gras is rendered (changes terraingrid)
#### **d_Terraindetail / Player can disable grass:**
    Default: 0 (Yes, enabled; 1 or No to disable it)
    If disabled players can not turn off gras (change terraingrid)
#### **d_EnableSimulationCamps / Enable simulation for enemy camps:**
    Default: 0 (Yes, enabled; 1 or No to disable it)
    If disabled the simulation for object compositions at main targets is enabled (means they can be destroyed)
    If disabled players can not turn off gras (change terraingrid)
#### **d_WithRevive / With revive:**
    Default: 0 (Yes, enabled; 1 or No to disable it)
    If disabled no revive is available, players can then only spawn at one of the available spawn points when they die
#### **d_WithReviveSpectating / With revive spectating:**
    Default: 0 (Yes, enabled; 1 or No to disable it)
    If disabled players can only see themself when they are in unconscious state
#### **d_only_medics_canrevive / Only medics can revive:**
    Default: 1 (disabled)
#### **xr_max_lives / Max lives (revive):**
    Default: 30
    Determines how many lives a player has
    Available options: 1, 5, 10, 20, 30, 40, 50 and Unlimited (-1)
#### **xr_lifetime / Life time:**
    Default: 300 (seconds)
    Time a player stays in unconscious state if nobody revives him/her or he/she does not respawn. If the time is up the player respawns at base
    Available options in seconds: 60, 120, 180, 240, 300, 600 and 1200
#### **xr_respawn_available_after / Respawn possible after:**
    Default: 5 (seconds)
    If a player dies it takes xr_respawn_available_after seconds until he/she can respawn
    Available options in seconds: 5, 30, 60, 90, 120, 180, 240, 300 and 600
#### **d_show_playernames / Show player names:**
    Default: 0 (Yes, enabled; 1 or No to show no player names for example above head)
#### **d_playernames_state / Default player name state:**
    Default: 1
    Available options:
    - Off (0)
    - Names (1)
    - Health (2)
#### **d_no_3rd_person / No 3rd person:**
    Default: 1 (No, disabled; 0 or Yes to enable 3rd person)
    If enabled turns off 3rd person view for players on foot (infantry) when 3rd person is enabled on the server
#### **d_show_player_marker / Player marker:**
    Default: 1
    Available options:
    - Off (0)
    - Name only (1)
    - Marker only (2)
    - Health (3)
#### **d_AutoKickTime / Air vecs autokick time:**
    Default: 1800 (seconds)
    Autokick time means that a player who connects the first time during the mission will be kicked out of attack planes and choppers so he/she doesn't waste them
    Available options in seconds: 0 (disabled), 60, 300, 1800 and 3600
#### **d_without_nvg / Without NVgoggles:**
    Default: 1 (No, disabled; 0 or Yes to remove nv goggles)
    If enabled removes night vision goggles from players and AI
#### **d_without_vec_ti / Disable vehicle TI:**
    Default: 1 (No, disabled; 0 or Yes to remove termal imaging)
    If enabled removes termal imaging from vehicles and weapons
#### **d_without_vec_nvg / Disable vehicle NVG:**
    Default: 1 (No, disabled; 0 or Yes to remove night vision)
    If enabled removes night vision from vehicles and weapons
#### **d_vec_at_farp / Add action menu "Spawn vehicle" to FARPs:**
    Default: 0 (Yes, enabled; 1 or No to remove the acion menu)
#### **d_engineerfull / Engineer full repair (old versions):**
    Default: 1 (No, disabled; 0 or Yes to enable it)
    If enabled an engineer has a lot more options to repair and refuel a vehicle when he has a toolkit in his bag
#### **d_enablefatigue / Disable fatigue:**
    Default: 1 (No, disabled; 0 or Yes to remove fatigue)
    If enabled (0, Yes) then players have no fatigue
#### **d_enablesway / Disable sway:**
    Default: 1 (No, disabled; 0 or Yes to remove sway)
    If enabled (0, Yes) then players will have no sway
#### **d_mhqvec_create_cooldown / Seconds till a player can create a new vec at MHQ:**
    Default: 120 (seconds)
    Available options in seconds: 0 (disabled), 60, 120, 300, 600, 1200 and 1800
#### **d_launcher_cooldown / Launcher Cooldown Time in seconds:**
    Default: 120 (seconds)
    Time it takes to fire a guided launcher again (too avoid players spamming targets with missiles)
    Available options in seconds: 0 (disabled), 60, 120, 180, 240 and 300
#### **d_enable_civs / Enable civilians**
    Default: 0 (No, disabled; 1 or Yes to enable civilians)
#### **d_civ_unitcount / Civilian unit count per group**
    Default: 10
    Available options: 10, 15, 20, 25 and 30
#### **d_civ_groupcount / Civilian group count per target**
    Default: 2
    Available options: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 and 10
#### **d_civ_pnts / Subtract score when a player kills a civilian:**
    Default: 3
    Available options: 0, 1, 2, 3, 4, 5, 10, 25, 50, 75 and 100
#### **d_enable_civ_vehs / Civilian vehicles - enabled**
    Default: 0 (Off)
    Available options: Off, Very Low (10), Low (25), Medium (50), High (75) and Maximum (100)
#### **d_enable_civ_vehs_rad / Civilian vehicles - spawn radius**
    Default: 250 (meters)
    Available options (in meters): 150, 250, 350 and 450
#### **d_enable_civ_vehs_locked / Civilian vehicles - lock vehicles**
    Default: 1 (Yes, enabled; 0 or No to disable)
#### **d_disable_airai / Disable enemy air**
    Default: 0 (No, air ai enabled; 1 or Yes to disable air ai)
#### **d_arty_unlimited / Disable artillery cooldown**
    Default: 0 (No, artillery cooldown enabled; 1 or Yes to disable artillery cooldown)
#### **d_pun_civ / Punish for killing a civilian**
    Default: 0 (No, disabled; 1 or Yes to enable score punishment when killing a civilian)
#### **d_occ_bldgs / Enemy AI will occupy buildings**
    Default: 1 (Yes, enabled; 0 or No to disable)
#### **d_occ_cnt / Garrisoned infantry group count - occupy mode**
    Default: 4
    Available options: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 15, 20, 25 and 30
#### **d_ai_awareness_rad / AI Advanced - enhanced awareness (common units)**
    Default: -1 (No)
    Available options in meters: No (-1), 10, 25, 50, 75, 100, 150, 200, 250, 300, 400, 450, 500, 550, 600, 650, 700, 800, 900 and 1000
#### **d_occ_rad / Occupy deployment radius**
    Default: 250 (meter)
    Available options (in meter): 125, 250 and 350
#### **d_ovrw_cnt / Garrisoned infantry group count - overwatch mode**
    Default: 2
    Available options: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 15, 20, 25 and 30
#### **d_ovrw_rad / Overwatch deployment radius**
    Default: 250 (meter)
    Available options (in meter): 125, 250 and 350
#### **d_amb_cnt / Garrisoned infantry group count - ambush mode**
    Default: 2
    Available options: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 15, 20, 25 and 30
#### **d_amb_rad / Ambush deployment radius**
    Default: 250 (meter)
    Available options (in meter): 125, 250 and 350
#### **d_snp_cnt / Garrisoned infantry group count - sniper mode**
    Default: 2
    Available options: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 15, 20, 25, 30 and 45
#### **d_snp_rad / Sniper deployment radius**
    Default: 425 (meter)
    Available options (in meter): 250, 425, 650 and 900
#### **d_snp_aware / Garrisoned infantry sniper mode - advanced awareness**
    Default: 0 (No, disabled; 1 or Yes to enable it)
#### **d_ai_pursue_rad / AI Advanced - enemy active pursuit radius**
    Default: -1 (no)
    Available options in meters: -1 (No), 10, 25, 50, 75, 100, 125, 150, 175, 200, 225, 250, 275, 300, 400, 500, 750 and 1000
#### **d_ai_aggressiveshoot / AI Advanced - enemy shoots aggressively at players**
    Default: 0 (No, disabled; 1 or Yes to enable it)
#### **d_ai_quickammo / AI Advanced - enemy granted frequent ammo refills**
    Default: 0 (No, disabled; 1 or Yes to enable it)
#### **d_snp_skill / Garrisoned infantry sniper mode - general skill**
    Default: -1
    Available options: -1 (default), 0.1, 0.2, 0.3, 0.4 (low), 0.5, 0.6 (medium), 0.7, 0.8 (hard), 0.9 and 1.0 (insane)
#### **d_snp_shake / Garrisoned infantry sniper mode - aimingShake skill**
    Default: -1
    Available options: -1 (default), 0.1, 0.2, 0.3, 0.4 (low), 0.5, 0.6 (medium), 0.7, 0.8 (hard), 0.9 and 1.0 (insane)
#### **d_max_bar_cnt / Maximum number of enemy infantry barracks**
    Default: 5
    Available options: 1, 2, 3, 4, 5, 6 and 7
#### **d_smallgrps / Reduce number of AI units in groups depending on player numbers**
    Default: 0 (Yes, enabled; 1 or No to disable it)
    Reduces enemy AI group size depending on player numbers. Lower player number, lower group count.
#### **d_max_camp_cnt / Maximum number of enemy camps to capture**
    Default: -1
    Available options: -1 (3-5), 1, 2, 3, 4 and 5
#### **d_camp_center / Locate the first enemy camp to capture near the center of the main target**
    Default: 0 (No, disabled; 1 or Yes to spawn the first camp close to the main target center)
#### **d_WithAmbientRadio / With ambient radio:**
    Default: 1 (Yes, enabled; 0 or No to disable
#### **d_with_3Dicon / With 3D draw icon above wreck repair/ammo point:**
    Default: 1 (Yes, enabled; 0 or No to disable
#### **d_with_ai / With AI recruitment:**
    Default: 1 (No, disabled; 0 or Yes to enable
    When AI recruitment is enabled all players can mark artillery targets, call in artillery, call in a drop aircraft, call in CAS. They are also all engineers and medics.</br>
#### **d_with_ai_features / With AI features but no AI recruit:**
    Default: 1 (No, disabled; 0 or Yes to enable
    Same as d_with_ai above, just no AI recruitment
#### **d_max_ai / Recruit AI (max.):**
    Default: 8
    Available options: 4, 6, 8, 10, 12, 14 and 16
#### **d_ai_alone_in_vehicle / AI can drive vehicle without a player inside:**
    Default: 0 (Yes, enabled; 1 or No to disable
#### **d_WithMHQTeleport / Teleport or spawn at MHQ:**
    Default: 0 (Yes, enabled; 1 or No to disable
#### **d_MHQDisableNearMT / Disable MHQ if less than x m away from MT:**
    Default: 500 (meter)
    Available options (in meter): 0 (Off), 500, 700, 900, 1000 and 2000
    Removes fuel from MHQ if closer than x meters away from the main target center
#### **d_NoMHQTeleEnemyNear / No MHQ tele when enemy near:**
    Default: 50 (meter)
    Available options (in meter): 0 (Disabled), 50, 100, 200 and 500
#### **d_with_mhq_camo / MHQ Camo enabled:**
    Default: 0 (Yes, enabled; 1 or No to disable
    Spawns a camo net over the MHQ
#### **d_WithTeleToBase / Enable teleport to base:**
    Default: 0 (Yes, enabled; 1 or No to disable
#### **d_respawnatsql / Respawn at Squad Leader:**
    Default: 0 (Yes, enabled; 1 or No to disable
#### **d_MTTowerSatchelsOnly / MT Tower Satchels only:**
    Default: 0 (Yes, enabled; 1 or No to disable
    Main target can only be destroyed by satchels if enabled
#### **d_sub_kill_points / Subtract score when a player dies:**
    Default: 0
    Available options: 0 (No), 1, 2, 3, 4, 5, 6, 7, 8, 9 and 10
#### **d_pilots_only / Only pilots can fly:**
    Default: 1 (No, disabled; 0 or Yes to enable
    If enabled a player needs pilot headgear and pilot uniform to fly
#### **d_WithLessArmor / Armor at main targets:**
    Default: 0
    Available options: 0 (Normal), 1 (Less) and 2 (None)
#### **d_WithLessArmor_side / Armor at side missions:**
    Default: 0
    Available options: 0 (Normal), 1 (Less) and 2 (None)
#### **d_EnemySkill / Skill Enemy:**
    Default: 0
    Available options: 1 (Low), 2 (Normal) and 3 (High)
#### **d_WithIsleDefense / With isle defense:**
    Default: 0 (Yes, enabled; 1 or No to disable
    Currently completely disabled as AI driving and path finding is not a strength of the game
#### **d_ParaAtBase / Parachute from base:**
    Default: 0 (Yes, enabled; 1 or No to disable
#### **d_HALOWaitTime / HALO at base wait time:**
    Default: 0
    Available options (in seconds): 0, 300, 600, 1800 and 3600
    Time a player has to wait till the next parajump from base
#### **d_WithJumpFlags / No parachute jump flags:**
    Default: 1 (No, disabled; 1 or Yes to enable
#### **d_HALOJumpHeight / HALO jump height:**
    Default: 2000 (meter)
    Available options (in meter): 500, 700, 888, 1000, 2000 and 5000
#### **d_LockArmored / Lock armored enemy armored vecs:**
    Default: 1 (No, disabled; 1 or Yes to enable
#### **d_LockCars / Lock armored enemy cars:**
    Default: 1 (No, disabled; 1 or Yes to enable
#### **d_LockAir / Lock armored enemy air vecs:**
    Default: 1 (No, disabled; 1 or Yes to enable
#### **d_enemy_vecs_lift / Enemy AI vehicles can be air lifted:**
    Default: 0 (Yes, enabled; 1 or No to disable
#### **d_maxnum_tks_forkick / Max number TKs for kick:**
    Default: 10
    Available options: 1, 2, 3, 5, 10, 20, 30, 40 and 1000000 (disable)
    Starting with 4.24 players won't get kicked but put into a jail for some time
#### **d_player_kick_shootingbase / Kick players shooting at base:**
    Default: 10
    Available options: 2, 3, 5, 10, 20, 30 and 1000 (No kick)
#### **d_no_teamkill / No teamkilling possible:**
    Default: 0 (Yes, enabled; 1 or No to disable
#### **d_sub_tk_points / Negative TK points:**
    Default: 10
    Available options: 0, 1, 5, 10, 20, 30 and 50
    Score a player gets subtracted for killing another player
#### **d_WreckDeleteTime / Delete wrecks after:**
    Default: 3600
    Available options: 1800, 3600, 5400, 7200 and -1 (Never)
    This is only for bonus vehicle wrecks players get when solving a side mission or a main target
#### **d_WreckMaxRepair / Wreck max repairs:**
    Default: 3
    Available options: 1, 2, 3, 4, 5, 10, 20 and 10000000 (Infinite)
    How often a bonus wreck can be repaired at the wreck point
#### **d_drop_radius / Air drop radius:**
    Default: 0 (meter)
    Available options (in meter): 0 (Exact position), 10, 30, 50 and 100
#### **d_drop_max_dist / Airdrop max. dist:**
    Default: 500 (meter)
    Available options (in meter): 100, 500, 1000, 2000, 5000 and 10000000 (Infinite)
