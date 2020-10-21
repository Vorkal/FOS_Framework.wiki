The framework has a built in checkpoint system and different way of handling respawns. All of these can be turned off in the settings.hpp.

# Checkpoints

The checkpoint system will be spawn dead players as close to their group as it possibly can. This function respects if the group is in a vehicle or on foot. 

The default settings look like this.
![](https://i.imgur.com/sFpii6a.png)

## Hide Bodies/Clear Bodies

The first option determines if dead bodies are removed when players are respawned. Clear bodies will clear the inventory of the dead player.

## Core Checkpoint Settings

**CHECKPOINTPOINTSYSTEM** Will turn the checkpoint system on or off. 

**INITIALPOINTAMOUNT** Will decide the amount of checkpoints the players have at mission start. This setting is global! This can not be used in TvTs yet. (The admin can give or take points away through the admin menu in game.)

**POINTSPAWN** Will decide if the players as close to their group as possible if set to true. If set to an array the players will spawn randomly between the positions defined in the array.

**POINTGEAR** Will choose if the players respawn with their starting gear "INIT" or with their gear they had on death "SAVED".

**POINTPROTECTION** Amount of safety time on spawn. 

## Checkpoint Callers

**CALLCHECKPOINTPERMISSIONS** Decides who can call a checkpoint. 0 is everyone, 1 is group leaders only, 2 is admin only.

**SPECTATORCHECKPOINTSLEFT** Allows if dead players can see how many checkpoints are left.

**SPECTATORCHECKPOINTSLEFT** Allows if dead players can call checkpoints.

**ANNOUNCEUSER** Shows who called the checkpoint to the whole server.

# Respawns

The checkpoint system can also be used as a respawn system. Say you wanted to have the players spawn at a FOB to resupply the surviving players. Place down an object and name it. Ex. sphere.

Then in the admin debug menu pass this function:

**[sphere,"INIT",3] spawn FOS_fnc_checkpointSystem;**

**Note!** This function runs locally, therefore if you want every player to respawn it must be run globally.
Ex. [sphere,"INIT",3] remoteExec ["FOS_fnc_checkpointSystem",0];

This function would spawn all dead players at the object named sphere, with their gear they had at mission start, with three seconds of spawn protection. 

**sphere** - An object, array, TRUE, or FALSE can be passed for the first variable. TRUE will default to the checkpoint system, FALSE will look to respawn system that you have scripted yourself. 

**"INIT"** - The second variable can have "INIT" or "SAVED". "INIT" will give players their gear from mission start, "SAVED" will give them their gear from time of death. 

**3** - The third variable will decide the amount of spawn protection they receive. 

If using Zeus Enhanced or other Zeusing tools, you can use a module to apply a variable name to an object. That object can then be used to spawn units at. (The VR sphere is a good item for this.)