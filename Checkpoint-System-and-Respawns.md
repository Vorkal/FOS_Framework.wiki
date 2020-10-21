The framework has a built in checkpoint system and different way of handling respawns. All of these can be turned off in the settings.hpp.

# Checkpoints

The checkpoint system will be spawn dead players as close to their group as it possibly can. This function respects if the group is in a vehicle or on foot. 

The default settings look like this.
![](https://i.imgur.com/sFpii6a.png)

## Hide Bodies/Clear Bodies

The first option determines if dead bodies are removed when players are respawned. Clear bodies will clear the inventory of the dead player.

## Core Checkpoint Settings

**CHECKPOINTPOINTSYSTEM** Will turn the checkpoint system on or off. 

**INITIALPOINTAMOUNT** Will decide the amount of checkpoints the players have at mission start. (The admin can give or take points away through the admin menu in game.)

**POINTSPAWN** Will decide if the players as close to their group as possible if set to true. If set to an array the players will spawn randomly between the positions defined in the array.

**POINTGEAR** Will choose if the players respawn with their starting gear "INIT" or with their gear they had on death "SAVED".

**POINTPROTECTION** Amount of safety time on spawn. 

## Checkpoint Callers

**CALLCHECKPOINTPERMISSIONS** Decides who can call a checkpoint. 0 is everyone, 1 is group leaders only, 2 is admin only.

**SPECTATORCHECKPOINTSLEFT** Allows if dead players can see how many checkpoints are left.

**SPECTATORCHECKPOINTSLEFT** Allows if dead players can call checkpoints.

**ANNOUNCEUSER** Shows who called the checkpoint to the whole server.