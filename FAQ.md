### Frequently Asked Questions (Work in Progress)

<br/>**<a name="Gameplay">Gameplay</a>**<br/><br/>
**Q: How can I call artillery strikes?**<br/>
A:<br/>
    * First, one has to mark an artillery target with a laser designator (or a binocular in the [IFA3](https://github.com/Xeno69/Domination/wiki/Versions-and-needed-mods-addons#IFA3) version). Look through the laser designator and you get a new action menu entry to mark the target. When the mark dialog shows, select the type and the number of salvoes.<br/>
    * If you play a normal Domination version without AI recruitment enabled then only squad leaders and artillery operators can mark artillery targets.<br/>
    * After an artillery target is marked an artillery operator has to call in the strike by opening the artillery dialog via the [Domination Menu](https://github.com/Xeno69/Domination/wiki/Player-Guide#domination-menu), select the marked target and hit the fire button. If AI recruitment is enabled all players can do that.<br/>

<br/><br/>**<a name="Database">Database</a>**<br/><br/>
**Q: How does the mission do autosave to database or how do I enable it?**<br/>
A: Simply set [d_db_auto_save](https://github.com/Xeno69/Domination/wiki/Additional-database-settings#d_db_auto_save)  in the dom_settings table to true<br/>

<br/><br/>**<a name="Editing">Editing</a>**<br/><br/>
**Q: How can I remove an item or items from Virtual Arsenal?**<br/>
A: For that you need to edit the mission itself. Open [init\fn_preinit.sqf](https://github.com/Xeno69/Domination/blob/cb62773dce217877a1ba3624817adeea0624b8fa/co30_Domination.Altis/init/fn_preinit.sqf#L2119) in a text editor and search for d_remove_from_arsenal<br/>
Select the correct array (rifles, launchers, etc) and add either the class name to the array or code to remove more than one class name at once (_this holds the class name in the code)<br/>