_Coming Soon_

**Below details subject to change**

https://drive.google.com/file/d/1tQIXORfhxRucwCHi6rlueOb8pM1MRb2V/view?usp=sharing

# Damage

## How damage is determined

Damage is determined almost exactly like the vanilla system with a view tweaks available to the mission maker

Here are some tweak-able parameters

Prevent instant kill - If a player is at **0 damage** and is shot for all of their health, they will instead lose 75% of their health. 


## states of incapacitation

A player hit may enter three different states of incapacitation based on calculation

### Down
This state will display a white border around the screen and will knock the player down into a ragdoll before adjusting into a incapacitated state. 
Once the player enters the incapacitation state, they can still get back into the fight by pressing their _move forward key_. 
However, they can only prone and their recoil will be extremely higher than usual.
 
This state has an almost non-existent bleed out time. 

NOTE: AI will re-target players who have chosen to use their weapon from a down state
### Incapacitated

This state will display a red border around the screen and will knock the player down into a rag doll before eventually moving them into a incapacitated state. The player will be unable to do anything except look around with their camera.

Players in this state will loop through different animations of grabbing onto an injured body part. The frequency and speed of these animations will be determined by how much time they have left to live. The animations may stop entirely as a player nears their death to simulate them going into "shock".

These visual detail can be used by medics to determine who has longer to live and who to prioritize. The player who is clutching their leg in agony is certainly injured and would like medical assistance, but the player nearby who hasn't moved recently may need immediate medical attention. Otherwise, they may bleed out before you get to them.


### Unconscious
This state will instantly put the player into a black screen with no audio. Often occurring before you even see what put you into this state. After an (currently randomized) allotted amount of time, the player will slowly fade back into a blurry consciousness. Though they will be unable to move anything except their head.

## How incapacitation state is determined
Incapacitation is triggered when any body part approaches 95% damage. After a body part reaches 0.95, the system will calculate the state of incapacitation based on the first body part it finds that has above 50% damage.

This is the priority order.
Head > Body > Arm > Legs 

If the Head is 50% damage then the state will be unconscious.
If the body or arm is 50% damage and the head is less than 50% then the state will be incapacitated
If the legs are 50% damage and nothing else is above that percent then the state will be down.

Even if the body has received 95% damage, the game will chose an unconscious state if the head has received 50% damage. 

# Healing

## Hold action
A hold action will appear on screen for players you may heal. You simply walk up and hold your action key to start healing them. Healing is done throughout the entire animation process. 

### when can you heal someone
The rules of vanilla medical apply to vanilla enhanced

-Medics can always heal damage.
-Non medics can only heal damage above 25%

### what happens if you cancel a heal
If you cancel a heal then your FAK will not be used up and you will quickly be able to use your weapon. All damage is slowly healed as the hold action progresses. This means that if you cancel the heal at 50% of the way through, then 50% of the healing will be applied and you can heal the other 50% later.

### how long does it take to heal
The duration to heal someone is determined based on their current damage. Since damage is healed over time using the hold action, this duration can change as you cancel and retry healing someone

The exact calculation is:
All damage (from 0 to 1) from all body parts (ArmA calculates damage in 12 different locations) added up and then multiplied by 2.


## 

# Reviving

