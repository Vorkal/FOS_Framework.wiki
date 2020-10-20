# Custom Chat commands
ArmA has several chat commands built in for the admin like #missions and #monitor. This Framework has some custom chat commands similar to those that make life easier for admins and users.

**This requires CBA active to work. This feature will silently fail if tried in Vanilla**
## Help
Help Command is turned on by default. This can be controlled with the variable `MESSAGEADMIN` in Settings.hpp

If a player types `#help message here` the current admin with receive a chat command that says `PLAYERNAME: message here` 

_Currently, the player is not notified if an admin could not be found._

## PM
PM command is logged admin by default. This can be controlled with the variable `PMPERMISSIONS` in Settings.hpp. The possible strings are "ALL", "admin", or "adminLogged".  
Admin is voted admins and #login admins. "adminLogged" means the admin must log in through the admin password

If a player with the correct permissions types: `#PM playername here is my message` then the message will be sent to playername as `Admin: here is my message`  
If a player attempts to #PM without the proper permissions then it will fail silently.  
If a player attempts to #PM with an incorrect name then they will receive `PM ERROR: %1 NOT FOUND` in their chat. %1 being the input given.

### Notes
* If someone is named "Player name" (They have spaces in their name) you must type #PM 'Player name' message here  
* You must use the player name. Variable name of the unit that player is using will not work.  


## Revive
Revive command is executable always by admin or adminlogged. If the command fails, the admin will be notified.

If the admin types: `#revive playername` then they will be revived using the checkpoint system.  

If the admin types: `#revive groupid` then all dead players in that group will be revived.

### Notes
*  The checkpoint system must be enabled (on by default)
*  Group ID can be found in the ORBAT or ACE bluforce tracker or FOS group markers
*  If the player has spaces in their name, you do not need to wrap the name in single quotes for this command because there are no parameters after the first input
* If try to revive a currently living player then nothing will happen
*  Currently, there is no way to control the revive parameters mid-mission. The parameters are grabbed from `POINTSPAWN` `POINTGEAR` and `POINTPROTECTION` in the settings.hpp file
 



