# BungeeCord support for Marriage Master
This Wiki page describes the current state of the BungeeCord support for Marriage Master.

## Limitations:
- There currently can only be one BungeeCord server for the entire network
- All servers that should be able to use Marriage Master must use the same BungeeCord server for all their players
- You must use MySQL or MariaDB as your database server

## Setup:
- Install Marriage Master on all servers that should be able to use it
- Setup Marriage Master to use MySQL (use the same database for all your servers)
- Change the following settings:
  - UUID_Type (should be set to the online mode of your BungeeCord server)
  - UseBungeeCord (musst be set to true)
- Make sure that all your servers use the same settings
- Install Marriage Master on your BungeeCord server
- Set the same settings you are already using for your Spigot servers for your BungeeCord server