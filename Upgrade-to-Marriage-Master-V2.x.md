[pcgfPluginLib]: https://github.com/GeorgH93/PCGF_PluginLib
[pcgfPluginLibAdvantages]: https://github.com/GeorgH93/MarriageMaster/wiki/Build-and-Mode-comparison#Advantages-of-using-the-PCGF-PluginLib

This page contains all the information necessary to successfully upgrade your server from Minepacks v1.x to v2.x.

If you are updating from v1.x please update to [v2.5.2.1](https://github.com/GeorgH93/MarriageMaster/releases/tag/v2.5.2.1) before updating to any newer version, otherwise you will lose your config and language file changes.

## Update to v2.5.2.1

1. Make sure your server fulfills the changed requirements.
2. Backup
3. Install the [v2.5.2.1](https://github.com/GeorgH93/MarriageMaster/releases/tag/v2.5.2.1) update
4. (PlacehoderAPI only) If you are using the MarriageMaster ecloud, remove it! Marriage Master v2 provides the placeholders directly to PAPI.
5. Update permissions, config file and language file

## Requirements

* Java 8
* Bukkit, Spigot or Paper for Minecraft 1.7.10 or newer
* (Optional) [PCGF PluginLib][pcgfPluginLib] ([Advantages of using the PCGF PluginLib][pcgfPluginLibAdvantages])

### Important requirement changes

* Dropped support for Java 7
* Dropped support for Minecraft version older than Minecraft 1.7
* Dropped support for Vault version below 1.4. Sorry for that, but the version is way too old!
* Dropped support for Minepacks version below 1.17.7