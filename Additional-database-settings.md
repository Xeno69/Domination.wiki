There are also some additional settings available in the database table **dom_settings**.
Please note that those settings will overwrite the ones in the mission init files. So don't do changes in the mission sqf files but in the dom_settings table for those variables (if you use the database).

- **<a name="d_use_sql_settings">d_use_sql_settings</a>**<br/>
  > Default: True<br/>
  > If set to true then the params from dom_params2 table will be used. If false then an admin can change the params in the server lobby or description.ext params values will be used.<br/>
- **<a name="d_db_auto_save">d_db_auto_save</a>**<br/>
  > Default: false<br/>
  > If set to true then mission progress will be saved automatically each time a main target is done or a sidemission is resolved.<br/>
  > When the mission starts again it will load the progress automatically.<br/>
  > After the last target is done the auto mission progress is deleted in the database.<br/>
- **<a name="d_reserved_slot">d_reserved_slot</a>**<br/>
  > Default: []<br/>
  > Here you can add reserved slots for admins, for example ["d_artop_1"]. Means, when a player doesn't log in as admin and choses such a slot he/she will be kicked to the server lobby<br/>
- **<a name="d_uid_reserved_slots">d_uid_reserved_slots</a>**<br/>  
  **<a name="d_uids_for_reserved_slots">d_uids_for_reserved_slots</a>**<br/>
  > Default (for both): []<br/> 
  > Almost the same as d_reserved_slot except that you can add the A3 UIDs for those slots in d_uids_for_reserved_slots so also non admin players have reserved slots<br/>
- **<a name="d_tt_points">d_tt_points</a>**<br/>
  > Default: [30,7,15,5,10,5,10,4,2]<br/>
  > Special points for the PvPvE TT version<br/>
  > 30, // points for the main target winner team<br/>
  > 7, // points if draw (main target)<br/>
  > 15, // points for destroying main target radio tower<br/>
  > 5, // points for main target mission<br/>
  > 10, // points for sidemission<br/>
  > 5, // points for capturing a camp (main target)<br/>
  > 10, // points that get subtracted when loosing a mt camp again<br/>
  > 4, // points for destroying a vehicle of the other team<br/>
  > 2 // points for killing a member of the other team<br/>
- **<a name="d_cas_available_time">d_cas_available_time</a>**<br/>
  > Default: 600 (seconds)<br/>
  > Time it takes till CAS is available again<br/>
- **<a name="d_ranked_a">d_ranked_a</a>**<br/>
  > Default: [20,[3,2,1,0],10,3,10,10,20,3,["Corporal","Sergeant","Lieutenant","Lieutenant","Sergeant","Corporal"],30,400,10,200,20,10,5,20,4,1,20,20,10,20]<br/>
  > d_ranked_a is used in the ranked version and some values if a SQL database is found and ranked is not on<br/>
  > 20, // points that an engineer must have to repair/refuel a vehicle<br/>
  > [3,2,1,0], // points engineers get for repairing an air vehicle, tank, car, other<br/>
  > 10, // points an artillery operator needs for a strike<br/>
  > 3, // points in the AI version for recruiting one soldier<br/>
  > 10, // points a player needs for an AAHALO parajump<br/>
  > 10, // points that get subtracted for creating a vehicle at a MHQ<br/>
  > 20, // points needed to create a vehicle at a MHQ<br/>
  > 3, // points a medic gets if someone heals at his Mash<br/>
  > ["Corporal","Sergeant","Lieutenant","Lieutenant","Sergeant","Corporal"], // Ranks needed to drive different vehicles, starting with: kindof wheeled APC, kindof Tank, kindof Helicopter (except the inital 4 helis), Plane, Ships/Boats, StaticWeapon<br/>
  > 30, // points that get added if a player is xxx m in range of a main target when it gets cleared<br/>
  > 400, // range the player has to be in to get the main target extra points<br/>
  > 10, // points that get added if a player is xxx m in range of a sidemission when the sidemission is resolved<br/>
  > 200, // range the player has to be in to get the sidemission extra points<br/>
  > 20, // points needed for an egineer to rebuild the support buildings at base<br/>
  > 10, // not used anymore !!! Was points needed to build MG Nest before<br/>
  > 5, // points needed in AI Ranked to call in an airtaxi<br/>
  > 20, // points needed to call in an air drop<br/>
  > 4, // points a medic gets when he heals another unit<br/>
  > 1, // points that a player gets when transporting others<br/>
  > 20, // points needed for activating satellite view<br/>
  > 20, // points needed to build a FARP (engineer)<br/>
  > 10, // points a player gets for reviving another player<br/>
  > 20, // points a Squad Leader needs for CAS<br/>
  > 20  // points a player gets for bringing a wreck to the repair point<br/>
- **<a name="d_points_needed">d_points_needed</a>**<br/>
  > Default: [20,50,90,140,200,270,500]<br/>
  > Points needed for to progress rank (Corporal, Sergeant, Lieutenant, Captain, Major, Colonel and General).<br/>
  > In non ranked version this is just cosmetics<br>
- **<a name="d_points_needed_db">d_points_needed_db</a>**<br/>
  > Default: [500,2000,5000,9000,14000,20000,30000]<br/>
  > Same as d_points_needed, but as player stats like score is saved and added to a database it needs a little bit more higher score to make it interesting<br/>
- **<a name="d_ai_groups_respawn_time">d_ai_groups_respawn_time</a>**<br/>
  > Default: [250,150,320,170]<br/>
  > These are the base and min respawn times for vehicle and inf groups at main targets (player numbers also count)<br/>
  > Inf base time, inf min time, vehicle base time, vehicle min time, all in seconds<br/>
  > Means, inf base time minus number of players but at least wait 150 to respawn a group, same for vehicles<br/>
- **<a name="d_set_pl_score_db">d_set_pl_score_db</a>**<br/>
  > Default: true<br/>
  > If set to false player score will not be saved to the database but will always be 0 when a Domination mission starts<br/>
- **<a name="d_launcher_cooldown">d_launcher_cooldown</a>**<br/>
  > Default: 120<br/>
  > Launcher cooldown time when a player fires a guided launcher. If set to 0 there will be no cooldown time<br/>