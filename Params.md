# Work in progress

**Domination** has quite a lot of params a logged in admin can change. If a database is used those params can also be changed in the dom_params2 database table (_using a database always overrides changes an admin may have made_). Or if someone wants to modify the mission they can also be changed in description.ext inside the mission root folder.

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
    > Default: 0, enabled<br/>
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
    > Default: 1 (disabled)<br/>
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
    > Default: 0 (enabled)<br/>
* **d_weather / Internal weather system:**<br/>
    > Default: 0 (enabled)<br/>
* **d_enable_fog / Enable fog (internal weather system):**<br/>
    > Default: 0 (enabled)<br/>
    > A3 new fog system<br/>
* **d_WithWinterWeather / With winter weather:**<br/>
    > Default: 1 (disabled)<br/>
    > Adds some winter weather elemnts like different environment coloring and snow<br/>
* **d_withsandstorm / With sandstorm:**<br/>
    > Default: 0 (enabled)<br/>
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
    > Default: 1 (disabled)<br/>
    > Removes first aid kits, makes only sense when using it in combination with FAK revive<br/>
* **d_timemultiplier / Time Multiplier (1 real second = x ingame seconds):**<br/>
    > Default: 1 (disabled)<br/>
    > If a value bigger than 1 is used time will run faster<br/>
    > Available values are 1, 6, 12, 30, 45, 60, 90 and 120<br/>
* **d_with_dynsim / Dynamic Simulation:**<br/>
    > Default: 0 (enabled)<br/>
    > If enabled the mission uses the game internal [Dynamic Simulation](https://community.bistudio.com/wiki/Arma_3_Dynamic_Simulation) <br/>
* **d_with_bis_dynamicgroups / With BIS Dynamic Groups (Squad Mgmt):**<br/>
    > Default: 0 (enabled)<br/>
    > If enabled the mission uses BIs [Dynamic Groups nmanagement dialog](https://community.bistudio.com/wiki/Arma_3_Dynamic_Groups) <br/>
    > It's available in the mission via Status Dialog (hold U-key to access the mission Status Dialog)<br/>
* **d_arsenal_mod / Use only mod weapons in [Virtual Arsenal](https://community.bistudio.com/wiki/Arma_3_Arsenal):**<br/>
    > Default: 0 (enabled)<br/>
    > If enabled and you use a [CUP version](https://github.com/Xeno69/Domination/wiki/Versions-and-needed-mods-addons#CUP) of the mission then only CUP weapons will show up in Virtual Arsenal<br/>
* **d_no_mortar_ar / Mortar bag packs in [Virtual Arsenal](https://community.bistudio.com/wiki/Arma_3_Arsenal):**<br/>
    > Default: 1 (No mortar bags)<br/>
    > If set to 1/No then no mortar bags will be added to [Virtual Arsenal](https://community.bistudio.com/wiki/Arma_3_Arsenal)<br/>
* **d_with_base_sabotage / With base sabotage:**<br/>
    > Default: 1 (disabled)<br/>
    > If set to 0 (Yes) then every now and then a group of elite soldiers will drop over your base and try to sabotage you<br/>
* **d_house_patrol / With enemy AI house patrol at main targets:**<br/>
    > Default: 0 (enabled)<br/>
* **d_pylon_lodout / Pylon loadout enabled:**<br/>
    > Default: 0 (enabled)<br/>
    > If enabled players will be able to change they [pylon loadout](https://community.bistudio.com/wiki/Arma_3_Vehicle_Loadouts) when they enter a vehicle (available via hold action menu on base)<br/>
* **d_pylon_noclust / Remove cluster ammo from pylon loadout**<br/>
    > Default: 0 (enabled)<br/>
    > Removes cluster bombs from pylon loadout if enabled because they cause too much lag in MP<br/>
* **d_without_sm_bonus / Without sidemission bonus vehicles:**<br/>
    > Default: 1 (disabled)<br/>
    > If enabled no side mission bonus vehicle spawns if a side mission is resolved (see [Malden NBV version](https://github.com/Xeno69/Domination/wiki/Versions-and-needed-mods-addons#NBV) )</br>