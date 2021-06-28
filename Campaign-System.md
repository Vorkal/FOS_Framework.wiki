# Campaign System
FOS_Framework contains a campaign system which allows you select specific objects to be persistent within your campaign. Health, cargo, and ammunition will carry over to the next mission from the previous mission.

## Important notes
Some important things to get out of the way

1. Highly experimental.
2. The campaign must be sequential. If you play mission 1 and then mission 3, nothing will be persistent as mission 2 has not been played
3. Multiple missions can be the same index but will overwrite data from their index. Meaning you can make a branching campaign.
4. Player gear can be set to persistent and is Player ID based and NOT slot based. Meaning players should take the same slots they do every mission because whatever they have will overwrite the roll
5. All missions in the campaign MUST overwrite have the exact same MISSIONKEY. It is recommended to use your name for the "Key" rather than a unique name for the campaign in order to keep the profilenamespace small on the server. Though do keep in mind that campaigns with the same "Key" will overwrite each other's data. So only play one campaign at a time if you choose to do this.
6. It is possible to make a campaign instantly go from one mission to the next without a slotting or briefing screen.


# How to set up.

The main settings are in the description.ext

* #define MISSIONPERSISTANCE false
* #define MISSIONKEY ""
* #define MISSIONINDEX -1
* #define SERVERCOMMANDPASSWORD "password"
* #define PERSISTENTPLAYERGEAR true
* #define REFILLPARTIALMAGS true
* #define SAVEARRAY []

MISSIONPERSISTANCE is the toggle that enables the campaign feature.
MISSIONKEY is the "key" that tells the system that your set of missions are part of the same campaign. 
MISSIONINDEX works with the "key" and tells the system _where_ in the campaign your mission is. When a mission is loaded the campaign system will check in the **previous index**  for any saved data to load into the mission.
SERVERCOMMANDPASSWORD is only required if you wish to have instant mission transitions without having to #missions

PERSISTENTPLAYERGEAR and REFILLPARTIALMAGS are just preference settings. While SAVEARRAY is a way to store objects into the list of objects to be transferred to the next mission. 

Setting up a campaign is fairly simple. The first step is to turn MISSIONPERSISTANCE to True. Then decide what your campaign's "key" is. Then set your first mission to missionindex 0. Then the mission will be index 1 and so on and so forth. Next, you choose what objects will be persistent and place them in the SAVEARRAY or do [objectName] call FOS_fnc_assignCampaignObject in the init of the object. 

That's it... You have a persistent campaign.