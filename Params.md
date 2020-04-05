# Work in progress

**Domination** has quite a lot of params a logged in admin can change. If a database is used those params can also be changed in the dom_params2 database table (_using a database always overrides changes an admin may have made_). Or if someone wants to modify the mission they can also be changed in description.ext inside the mission root folder (again, if a database is used the database params values will override description.ext values).

***

**Available params (first description.ext/database, second server lobby):**
* **d_MainTargets_num / Main Targets**<br/>
    > Default: Complete, ordered (-1 in description.ext)<br/>
    > Number of main targets that will be played. Number depends on the island used<br/>
    > Complete, ordered means all targets will be used in proper sequence<br/>
* **d_TimeOfDay / Time of day**<br/>
    > Default: 7<br/>
    > Mission start time, available 00:00 - 23:00, 1 hour steps<br/>
* **d_with_targetselect / Players can select next main target:**<br/>
    > Default: 0, (Yes, enabled; 1 or No to disable it)<br/>
    > Players can select the next main target by map click<br/>
* **d_with_targetselect_count / Players can select from available targets:**<br/>
    > Default: 4<br/>
    > Number of main targets players can select next target, Entire map/-1 for all targets<br/>
* **d_MissionType / Mission Type:**<br/>
    > Default: 0<br/>
    > Available options:<br/>
    > - Default Mission Type (0), means main targets and side missions can be played<br/>
    > - Main Targets Only (1), only main targets will spawn<br/>
    > - Side Missions Only (2), only side missions will show up<br/>
* **d_with_ranked / Ranked:**<br/>
    > Default: 1 (No, disabled; 0 or Yes to enable it)<br/>
    > If ranked mode is enabled then players need a specific rank to have access to better weapons, to fly attack planes and choppers. Calling in for example CAS costs score and so on<br/>
* **d_bonus_vec_type / Bonus vehicles:**<br/>
    > Default: 0<br/>
    > Available options:<br/>
    > - Normal (0)<br/>
    > - No sidemission bonus vehicles (1)<br/>
    > - No main target bonus vehicles (2)<br/>
    > - No bonus vehicles at all (3)<br/>
* **d_ao_check_for_ai / Seize condition for main target:**<br/>
    > Default: 1<br/>
    > Available options:<br/>
    > - All camps captured and radio tower destroyed (0)<br/>
    > - Low number of AI units, all camps captured and radio tower destroyed (1)<br/>
    > - Low number of AI units and radio tower destroyed (2)<br/>
* **d_mt_respawngroups / Respawn main target enemy AI groups as reinforcements:**<br/>
    > Default: 0 (Yes, enabled; 1 or No to disable it)<br/>
* **d_weather / Internal weather system:**<br/>
    > Default: 0 (Yes, enabled; 1 or No to disable it)<br/>
* **d_enable_fog / Enable fog (internal weather system):**<br/>
    > Default: 0 (Yes, enables; 1 or No to disable it)<br/>
    > A3 new fog system<br/>
* **d_WithWinterWeather / With winter weather:**<br/>
    > Default: 1 (No, disabled; 0 or Yes to enable it)<br/>
    > If enabled (0) it adds some winter weather elemnts like different environment coloring and snow<br/>
* **d_withsandstorm / With sandstorm:**<br/>
    > Default: 0 (Yes, enabled; 1 or No to disable it)<br/>
    > Enabled on islands where it makes sense, like Altis for example<br/>
* **d_MaxNumAmmoboxes/ Max. number ammo boxes:**<br/>
    > Default: 10<br/>
    > Maximum number of ammo boxes which can be dropped from vehicles (loaded from ammo point at base)<br/>
    > Available values are 10, 20 and 30<br/>
* **d_max_truck_cargo / Engineer truck cargo capacity:**<br/>
    > Default: 6<br/>
    > Maximum number of static weapons an engineer can load into an engineer truck<br/>
    > Available values are 1, 3, 6, 9, 12 and 16<br/>
* **d_no_faks / Remove Fist Aid Kits:**<br/>
    > Default: 1 (No, disabled; 0 or Yes to remove FAKs)<br/>
    > Removes first aid kits, makes only sense when using it in combination with FAK revive<br/>
* **d_timemultiplier / Time Multiplier (1 real second = x ingame seconds):**<br/>
    > Default: 1 (disabled)<br/>
    > If a value bigger than 1 is used time will run faster<br/>
    > Available values are 1, 6, 12, 30, 45, 60, 90 and 120<br/>
* **d_with_dynsim / Dynamic Simulation:**<br/>
    > Default: 0 (Yes, enabled; 1 or No to disable it)<br/>
    > If enabled the mission uses the game internal [Dynamic Simulation](https://community.bistudio.com/wiki/Arma_3_Dynamic_Simulation)<br/>
* **d_with_bis_dynamicgroups / With BIS Dynamic Groups (Squad Mgmt):**<br/>
    > Default: 0 (Yes, enabled; 1 or No to disable it)<br/>
    > If enabled the mission uses BIs [Dynamic Groups nmanagement dialog](https://community.bistudio.com/wiki/Arma_3_Dynamic_Groups)<br/>
    > It's available in the mission via Status Dialog (hold U-key to access the mission Status Dialog)<br/>
* **d_arsenal_mod / Use only mod weapons in [Virtual Arsenal](https://community.bistudio.com/wiki/Arma_3_Arsenal):**<br/>
    > Default: 0 (Yes, enabled; 1 or No to disable it)<br/>
    > If enabled and you use a [CUP version](https://github.com/Xeno69/Domination/wiki/Versions-and-needed-mods-addons#CUP) of the mission then only CUP weapons will show up in Virtual Arsenal<br/>
* **d_no_mortar_ar / Mortar bag packs in [Virtual Arsenal](https://community.bistudio.com/wiki/Arma_3_Arsenal):**<br/>
    > Default: 1 (No, mortar bags; 0 or Yes to add them again)<br/>
    > If set to 1/No then no mortar bags will be added to [Virtual Arsenal](https://community.bistudio.com/wiki/Arma_3_Arsenal) (0 to make mortars show again)<br/>
* **d_with_base_sabotage / With base sabotage:**<br/>
    > Default: 1 (No)<br/>
    > If set to 0 (Yes) then every now and then a group of elite soldiers will drop over your base and try to sabotage you<br/>
* **d_house_patrol / With enemy AI house patrol at main targets:**<br/>
    > Default: 0 (Yes, enabled; 1 or No to disable it)<br/>
* **d_pylon_lodout / Pylon loadout enabled:**<br/>
    > Default: 0 (Yes, enabled; 1 or No to disable it)<br/>
    > If enabled players will be able to change they [pylon loadout](https://community.bistudio.com/wiki/Arma_3_Vehicle_Loadouts) when they enter a vehicle (available via hold action menu on base)<br/>
* **d_pylon_noclust / Remove cluster ammo from pylon loadout**<br/>
    > Default: 0 (Yes, enabled; 1 or No to add cluster bombs again)<br/>
    > Removes cluster bombs from pylon loadout if enabled because they cause too much lag in MP<br/>
* **d_without_sm_bonus / Without sidemission bonus vehicles:**<br/>
    > Default: 1 (No, disabled; 0 or Yes for no bonus vecs)<br/>
    > If enabled no side mission bonus vehicle spawns if a side mission is resolved (see [Malden NBV version](https://github.com/Xeno69/Domination/wiki/Versions-and-needed-mods-addons#NBV) )</br>
* **d_with_minefield / With minefield at main targets:**<br/>
    > Default: 0 (Yes, enabled; 1 or No to disable minefields)<br/>
    > Sometimes spawns a random minefield at main targets if enabled<br/>
* **d_va_percentage / Limit Virtual Arsenal ammo box access too 1000**<br/>
    > Default: 0 (Yes, enabled; 1 or No for no limit)<br/>
    > If enabled players can only access a dropped ammo box about 1000 times before it gets deleted<br/>
* **d_InitialViewDistance / Initial Viewdistance:**<br/>
    > Default: 1600 (meter)<br/>
    > Inital client viewdistance, available are (in meter) 1000, 1600, 2000, 3000, 3500, 4000, 4500 and 5000<br/>
* **d_MaxViewDistance / Maximum Viewdistance:**<br/>
    > Default: 5000 (meter)<br/>
    > Maximum viewdistance a client can select via Status Dialog. Available are (in meter) 2000, 3000, 4000, 5000, 6000, 7000, 8000, 9000 and 10000<br/>
* **d_ViewdistanceChange / Viewdistance changable:**<br/>
    > Default: 0 (Yes, enabled; 1 or No for no vd change)<br/>
    > If disabled players can not change their client viewdistance<br/>
* **d_GrasAtStart / Grass:**<br/>
    > Default: 0 (Yes, enabled; 1 or No to disable it)<br/>
    > If disabled then no gras is rendered (changes terraingrid)<br/>
* **d_Terraindetail / Player can disable grass:**<br/>
    > Default: 0 (Yes, enabled; 1 or No to disable it)<br/>
    > If disabled players can not turn off gras (change terraingrid)<br/>
* **d_WithRevive / With revive:**<br/>
    > Default: 0 (Yes, enabled; 1 or No to disable it)<br/>
    > If disabled no revive is available, players can then only spawn at one of the available spawn points when they die<br/>
* **d_WithReviveSpectating / With revive spectating:**<br/>
    > Default: 0 (Yes, enabled; 1 or No to disable it)<br/>
    > If disabled players can only see themself when they are in unconscious state<br/>
* **d_only_medics_canrevive / Only medics can revive:**<br/>
    > Default: 1 (disabled)<br/>
* **xr_max_lives / Max lives (revive):**<br/>
    > Default: 30<br/>
    > Determines how many lives a player has<br/>
    > Available options: 1, 5, 10, 20, 30, 40, 50 and Unlimited (-1)<br/>
* **xr_lifetime / Life time:**<br/>
    > Default: 300 (seconds)<br/>
    > Time a player stays in unconscious state if nobody revives him/her or he/she does not respawn. If the time is up the player respawns at base<br/>
    > Available options in seconds: 60, 120, 180, 240, 300, 600 and 1200<br/>
* **xr_respawn_available_after / Respawn possible after:**<br/>
    > Default: 5 (seconds)<br/>
    > If a player dies it takes xr_respawn_available_after seconds until he/she can respawn<br/>
    > Available options in seconds: 5, 30, 60, 90, 120, 180, 240, 300 and 600<br/>
* **d_show_playernames / Show player names:**<br/>
    > Default: 0 (Yes, enabled; 1 or No to show no player names for example above head)<br/>
* **d_playernames_state / Default player name state:**<br/>
    > Default: 1<br/>
    > Available options:<br/>
    > - Off (0)<br/>
    > - Names (1)<br/>
    > - Health (2)<br/>
* **d_no_3rd_person / No 3rd person:**<br/>
    > Default: 1 (No, disabled; 0 or Yes to enable 3rd person)<br/>
    > If enabled turns off 3rd person view for players on foot (infantry) when 3rd person is enabled on the server<br/>
* **d_show_player_marker / Player marker:**<br/>
    > Default: 1<br/>
    > Available options:<br/>
    > - Off (0)<br/>
    > - Name only (1)<br/>
    > - Marker only (2)<br/>
    > - Health (3)<br/>
* **d_AutoKickTime / Air vecs autokick time:**<br/>
    > Default: 1800 (seconds)<br/>
    > Autokick time means that a player who connects the first time during the mission will be kicked out of attack planes and choppers so he/she doesn't waste them<br/>
    > Available options in seconds: 0 (disabled), 60, 300, 1800 and 3600<br/>
* **d_without_nvg / Without NVgoggles:**<br/>
    > Default: 1 (No, disabled; 0 or Yes to remove nv goggles)<br/>
    > If enabled removes night vision goggles from players and AI<br/>
* **d_without_vec_ti / Disable vehicle TI:**<br/>
    > Default: 1 (No, disabled; 0 or Yes to remove termal imaging)<br/>
    > If enabled removes termal imaging from vehicles and weapons<br/>
* **d_without_vec_nvg / Disable vehicle NVG:**<br/>
    > Default: 1 (No, disabled; 0 or Yes to remove night vision)<br/>
    > If enabled removes night vision from vehicles and weapons<br/>
* **d_vec_at_farp / Add action menu "Spawn vehicle" to FARPs:**<br/>
    > Default: 0 (Yes, enabled; 1 or No to remove the acion menu)<br/>
* **d_engineerfull / Engineer full repair (old versions):**<br/>
    > Default: 1 (No, disabled; 0 or Yes to enable it)<br/>
    > If enabled an engineer has a lot more options to repair and refuel a vehicle when he has a toolkit in his bag<br/>
* **d_enablefatigue / Disable fatigue:**<br/>
    > Default: 1 (No, disabled; 0 or Yes to remove fatigue)<br/>
    > If enabled (0, Yes) then players have no fatigue<br/>
* **d_enablefatigue / Disable sway:**<br/>
    > Default: 1 (No, disabled; 0 or Yes to remove sway)<br/>
    > If enabled (0, Yes) then players will have no sway<br/>
* **d_mhqvec_create_cooldown / Seconds till a player can create a new vec at MHQ:**<br/>
    > Default: 120 (seconds)<br/>
    > Available options in seconds: 0 (disabled), 60, 120, 300, 600, 1200 and 1800<br/>
* **d_launcher_cooldown / Launcher Cooldown Time in seconds:**<br/>
    > Default: 120 (seconds)<br/>
    > Time it takes to fire a guided launcher again (too avoid players spamming targets with missiles)<br/>
    > Available options in seconds: 0 (disabled), 60, 120, 180, 240 and 300<br/>
* **d_enable_civs / Enable civilians**<br/>
    > Default: 0 (No, disabled; 1 or Yes to enable civilians)<br/>
* **d_civ_unitcount / Civilian unit count per group**<br/>
    > Default: 10<br/>
    > Available options: 10, 15, 20, 25 and 30<br/>
* **d_civ_groupcount / Civilian group count per target**<br/>
    > Default: 2<br/>
    > Available options: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 and 10<br/>
* **d_civ_pnts/ Subtract score when a player kills a civilian:**<br/>
    > Default: 3<br/>
    > Available options: 0, 1, 2, 3, 4, 5, 10, 25, 50, 75 and 100<br/>
* **d_disable_airai / Disable enemy air**<br/>
    > Default: 0 (No, air ai enabled; 1 or Yes to disable air ai)<br/>
* **d_arty_unlimited / Disable artillery cooldown**<br/>
    > Default: 0 (No, artillery cooldown enabled; 1 or Yes to disable artillery cooldown)<br/>