If you want to have an enemy faction that doesn't have a faction in the editor you can use the loadout array function to make your own custom AI faction.

**This function requires CBA!**

### **Step 1**

First you need to write the variables for the units you want to dress up! Go into settings.hpp and go to this section.

![](https://i.imgur.com/TmPKHRb.png)

Then type in the variable name of the unit you want to dress up. 

![](https://i.imgur.com/Muud1Bq.png)

For this example we'll be using the name test.

### **Step 2**

Now you need to go to the Eden editor and place down the unit you want to dress up. In this example a default NATO Rifleman has been placed.

![](https://i.imgur.com/3FOsHom.png)

Then it's time to dress up the unit how you want. Say you think the MX is too futuristic and want all NATO soldiers to have a SPAR instead. Using the arsenal give the unit the loadout you want.

![](https://i.imgur.com/iJEaySN.png)

Now go in game and see that all units who share the same classname will be given that loadout. This can be used by Zeus as well and the loadouts of placed units can be updated if a Zeus edits the loadout of the variable name using arsenal.

![](https://i.imgur.com/Zw1BzUJ.png)

This can also be used to make a whole army by passing multiple variable names.

![](https://i.imgur.com/pg4TstW.png)