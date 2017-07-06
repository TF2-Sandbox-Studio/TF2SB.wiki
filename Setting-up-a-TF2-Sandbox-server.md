This tutorial will help guide you through the steps in installing the TF2 Sandbox gamemode files, including the SourceMod files, required extensions.

This tutorial will assume that you have already had at least some experience in installing files into servers.

## Step 1: Installing the plugin

**Extensions:**
* [TF2Items](https://builds.limetech.io/?p=tf2items)
* [(Optional) SteamWorks](http://users.alliedmods.net/~kyles/builds/SteamWorks/)
* [VPhysics](https://builds.limetech.io/?project=vphysics)

**Plugins:**
* [[Optional] SteamWorks GameDesc Override](https://forums.alliedmods.net/showthread.php?p=2232352)

Download the plugin files from the latest release [here](https://github.com/Danct12/TF2SB), then extract all the files into your sourcemod folder. If you don't know where to extract it, it is the folder where the "sourcemod" folder is located. If asked to replace, then select Yes.

If you want to change your game description, install:
* [SteamWorks GameDesc Override](https://forums.alliedmods.net/showthread.php?p=2232352)

## Step 2 (optional): Customize your props list

Open configs/buildmod/props.ini file using Notepad++ or any text editor programs. **DO NOT OPEN WITH WINDOWS NOTEPAD!**

At the end of the file, add a new line:

"propaliasname", "models/your/models/location/file.mdl", "prop_dynamic_override", "Prop Name"

**For example:**

"antlionhill", "models/props_wasteland/antlionhill.mdl", "prop_dynamic_override", "Antlion Hill"

* "antlionhill" stands for the prop alias, it must not be conflict with other props name, or they won't spawn.
* "models/props_wasteland/antlionhill.mdl" stands for your model location.
* "prop_dynamic_override" stands for props type, we do not give you support for any other props type.
* "Antlion Hill" stands for the name of the prop should show on the spawn menu, as well after spawn. **If this is not filled, it'll be blank.**

After done, reload BuildMod_Creator and BuildMod_SimpleMenu and you should be ready to go!