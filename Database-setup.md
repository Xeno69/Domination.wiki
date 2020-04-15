Domination does currently support [extDB3 from torndeco](https://bitbucket.org/torndeco/extdb3/wiki/Home) . Support for [Intercept DB](https://github.com/intercept/intercept-database) is also in the works but not yet finished.

The following is based on the free mySQL database [mariaDB](https://mariadb.org/)
<br/>
<br/>
1. You need to download the required files
   - [mariaDB download](https://downloads.mariadb.org/)
   - [extDB3 download](https://bitbucket.org/torndeco/extdb3/downloads/)

2. Now install all the packages and copy some files in the correct folders
   * Install mariadb (and don’t forget to install the HeidiSQL tool from mariadb too).
   * Install @extDB3 into your Arma 3 server folder.
     **It is very important that you don't forget to copy the tbbmalloc dll files, both, from your extDB3 download folder to the A3 server folder or A3 game folder for a host.**

3. Once mariaDB is installed open HeidiSQL and connect as root to the database (root password is set during mariaDB installation).
   * Choose _File->Execute SQL_ and select the Domination.sql file which you can find inside the Domination 7z File (I hope it is _File->Execute SQL_ as I only have the german version of HeidiSQL). This should create the Domination database.
   * Now open the user management in Tools (still HeidiSQL) and create a new user. It’s up to you how you name this new user. Just make sure that you add the Domination object (green button on the right, new object?) and give the user the following rights:

   * ![DB Rights](https://github.com/Xeno69/Domination/blob/master/rights.jpg)
4. Copy the domination-custom.ini file from the Domination 7z download @extDB3\sql_custom folder to the @extDB3\sql_custom folder in your Arma 3 server directory.
5. Do the same with the extdb3-conf.ini file from the Domination 7z download @extDB3 folder. Copy it to the @extDB3 folder in your Arma 3 server directory.
6. Open extdb3-conf.ini in your Arma 3 @extDB3 folder with a text editor and add the Domination user and the password for the Domination user (the ones from mariaDB that you set with HeidiSQL. **Don't use your root user and password**!).
    > [Domination]<br/>
    > IP = 127.0.0.1<br/>
    > Port = 3306<br/>
    > Username = yourdbuserwithaccesstodominationdb<br/>
    > Password =  thepasswordoftheuser<br/>
    > Database = domination<br/>
7. Now start your server with -servermod=@extDB3 and DB support should work as soon as you start the mission.
<br/>
<br/>
The first run of the mission will add all available Params from the mission to the dom_params2 table. You are now able to change all params directly in the database dom_params2 table.
Please don't forget that the values in dom_params2 table will always overwrite the params a logged in admin may choose in server lobby or changes you've made to description.ext!!!
<br/>
<br/>
Now player stats will be saved to the players table in the database and mission progress can be saved to a missionsave table (from inside the mission or automatically).