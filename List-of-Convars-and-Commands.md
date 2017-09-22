# Convars:
These are the convars, you cannot use it as a chat command or sm_ command. These CAN ONLY be used by sm_cvar or directly from server console.


| Name         | Arguments                                                        |
|--------------|------------------------------------------------------------------|
|sbox_enable   | 0 = Disabled, 1 = Only for Admins, 2 = Turn On for all players   |
|sbox_noowner  | 0 = Enable Prop Protection, 1 = Disable Prop Protection          |
|sbox_noclip   | 0 = Disable Noclip, 1 = Enable Noclip                            |
|sbox_maxpropsperplayer | Player props limit |
|sbox_maxragdolls | Max Ragdolls for Admins |
|sbox_maxprops | Max Server Props, DO NOT CHANGE THIS UNLESS YOU KNOW WHAT YOU'RE DOING. |
| sbox_tag     | Add "tf2sb" into server tag |
| sbox_gamedesc | Change Game Name to TF2 Sandbox version |

# Commands:
Any commands that starts with "sm_" can be executed in chat by ! or / with or without "sm_".

|Name | Arguments | Flag | Description |
|-----|-----------|------|-------------|
|sm_my | | | Show your current prop limit and prop spawned |
|sm_version | | |Show TF2SB Core version|
|sm_bl | <#userid\|name> | s | Add clients to TF2SB Blacklist |
|sm_unbl | <#userid\|name> | s | Remove clients from TF2SB Blacklist |
|+copy (as a bind)| | | Copy a prop, release the button to paste |
|sm_spawnprop / sm_prop | prop name | | Spawn a prop using command list method, useful for scripting |
|sm_skin | <skin number> | | Change Skin of a Prop |
|sm_color | R G B | | Color a prop using RGB format |
|sm_render | alpha fx R G B | | Change a prop render mode |
|sm_rotate / sm_r | x y z | | Rotate a entity |
|sm_accuraterotate / sm_ar | x y z | | Rotate a entity from 0 0 0 |
|sm_move | x y z | | Move a prop |
|sm_sdoor | 1-7 | | Create a door, can be opened by press or shoot |
|sm_ld | brightness r g b | | Advanced Light Spawner |
|sm_fly | | | Noclip |
|sm_setname | Prop Name | | Change name of a prop |
|sm_simplelight | | | Spawn a Light, in a very simple way |
|sm_propdoor| | | Making a door, in prop_door way |
|sm_propscale | number | | Resize a prop |
|sm_reload_tf2sb| | z | Rebuild Spawnmenu Cache|
|sm_god| | | Godmode |
|+grab (as a bind) | | | Grab a prop, release the button to finish grab|
|sm_delall| | | Delete everything you spawned |
|sm_del | | | Delete that entity in front of you |
|sm_toolgun / sm_t | | | Toolgun |
|sm_build / sm_sandbox | | | Open the build menu |
|sm_g | | | Physgun |
|sm_resupply | | | Resupply your self |
|sm_tf2sb | | | Show TF2SB Credits |
|sm_fda| <#userid\|name>| s | Remove everything that the player has spawned |
|hidehudtf2sb | | | Hide your game HUD, recommended to bind it before you accidentally press the chat button|

