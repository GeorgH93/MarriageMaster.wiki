# Migrating file based storage into MySQL:
This article describes how to migrate from the file based storage back-end to a MySQL database server.
Please note, the tool to migrate is currently in alpha state, there are some bugs and some stuff isn't finished yet.

## Requirements:
* MySQL server to migrate to
* Ability to run java applications
* Some time (if you have a lot of players it may takes some minutes to migrate the database)
* The database converter
* * Download: http://ci.pcgamingfreaks.at/job/Bukkit_MarriageMaster_FilesToMySQLConverter/lastSuccessfulBuild/artifact/target/MarriageMaster_FilesToMySQLConverter-1.0-SNAPSHOT.jar
* * Source Code: https://github.com/GeorgH93/Bukkit_MarriageMaster/tree/FilesToMySQLConverter

## How to migrate it:
1. Configure your MySQL server settings in the plugins config.yml. Don't start the server just set it up.
2. Download the [database converter](http://ci.pcgamingfreaks.at/job/Bukkit_MarriageMaster_FilesToMySQLConverter/lastSuccessfulBuild/artifact/target/MarriageMaster_FilesToMySQLConverter-1.0-SNAPSHOT.jar) and put it next to the plugins config.yml an the players folder.
3. Start it from the command line (java -jar MarriageMaster_FilesToMySQLConverter-1.0-SNAPSHOT.jar)
4. Wait till the program is finished.
5. Now you should be able to start the server and use the MySQL database.

## Notes for users using shared hosting:
This isn't a bukkit/spigot plugin, you will have to run it manually. Therefore you can't use it on most Minecraft server host's.
If you would like to migrate your old file based database to a MySQL one you will have to download the plugins data folder and run it on your PC. However this only works if your MySQL server accepts connections from your pc. 

## Known problems:
* May cause errors on not empty tables
* Marriage date get replaced with migration date