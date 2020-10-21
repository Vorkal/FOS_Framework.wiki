The framework has a built in checkpoint system and different way of handling respawns. All of these can be turned off in the settings.hpp.

# Checkpoints

The checkpoint system can be configured with several different settings

The default settings look like this.
![](https://i.imgur.com/sFpii6a.png)

Checkpoint System is the core functionality  
Checkpoint Point System is a feature that depends on Checkpoint System. 

## Checkpoint System Settings

**HIDEBODIES** Will make bodies sink into the ground on respawn  
**CLEARBODIES** Will make bodies have their gear removed once the player respawns

## Checkpoint Point System Settings

**CHECKPOINTPOINTSYSTEM** Will turn the checkpoint point system on or off. 

**INITIALPOINTAMOUNT** Will decide the amount of checkpoints the players have at mission start. This setting is global! This can not be used in TvTs yet. (The admin can give or take points away through the admin menu in game.)

**POINTSPAWN** Will determine how players are spawned when the point system is called. Options are TRUE, FALSE, OBJECT, AND ARRAY. True is an autocalculated respawn. False just spawns the player and allows you to control spawn behaviour from the onPlayerRespawn.sqf file. and Object or Array can be variable names of locations you wish players to spawn at. Every player will choose a different location to spawn at when using an array  

**POINTGEAR** Will choose if the players respawn with their starting gear "INIT" or with their gear they had on death "SAVED".

**POINTPROTECTION** Amount of safety time on spawn. 

**CALLCHECKPOINTPERMISSIONS** Decides who can call a checkpoint. 0 is everyone, 1 is group leaders only, 2 is admin only.

**SPECTATORCHECKPOINTSLEFT** Allows if dead players can see how many checkpoints are left.

**SPECTATORCHECKPOINTSLEFT** Allows if dead players can call checkpoints.

**ANNOUNCEUSER** Shows who called the checkpoint to the whole server.

# Respawns

The checkpoint system can also be used as a respawn system. Say you wanted to have the players spawn at a FOB to resupply the surviving players. Place down an object and name it. Ex. sphere.

Then in the admin debug menu or whatever environment you want, pass this function:

**[sphere,"INIT",3] spawn FOS_fnc_checkpointSystem;**

This would spawn all dead players who executed this function at the object named sphere, with their gear they had at mission start, with three seconds of spawn protection. 

**Note!** This function runs locally and does not send its instructions over the network! Meaning the client must be able to read the script in order to revive. If you were to local exec `[sphere,"INIT",3] spawn FOS_fnc_checkpointSystem;` then only you would revive. If you hit global exec then the entire server would revive (if dead).

You can use this local functionality to do things like this  
Ex: Run for every user even from a server only trigger `[sphere,"INIT",3] remoteExec ["FOS_fnc_checkpointSystem",0];`  
Ex: Run for every west player from a server only trigger `[sphere,"INIT",3] remoteExec ["FOS_fnc_checkpointSystem",west];`  
Ex: Run for only the player with the variable name test from a server only trigger `[sphere,"INIT",3] remoteExec ["FOS_fnc_checkpointSystem",test];` 

Please look at this [Documentation](https://community.bistudio.com/wiki/Multiplayer_Scripting) of how script locality works if you are unsure  

**sphere** - An object, array, TRUE, or FALSE can be passed for the first variable. TRUE will make the system auto calculate the best possible spawn for that unit. The priority is: `Group Leader > Group member > nearby player group > previous location`. If the selected spawn group is in a vehicle then it will try to spawn them in a vehicle owned by that group. If it can't then they will just spawn near a vehicle the group currently owns. Seating Priority is `Driver > Commander > Gunner > FFV seats > cargo seats` FALSE will look to respawn system that you have scripted yourself. 

**"INIT"** - The second variable can have "INIT" or "SAVED" or "". "INIT" will give players their gear from mission start, "SAVED" will give them their gear from time of death. An empty string will not manipulate a player's loadout in any way. Allowing you to take over that behavior, if you wish.

**3** - The third variable will decide the amount of  time they receive spawn protection. (not protected from scripted damage like the command `setDamage`) 

If using Zeus Enhanced or other Zeusing tools, you can use a module to apply a variable name to an object. That object can then be used to spawn units at. (The VR sphere is a good item for this.)