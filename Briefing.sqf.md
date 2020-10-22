# BRIEFING.SQF
Briefing.sqf is a file in the root directory of the Framework that is separated from the code part of creating a briefing. You only need to fill in the empty strings

If you leave a string empty, the record will simply not be created.
## BRIEFING TYPES

There are five briefing types currently: Player, West, East, Independent, and Admin.  
These briefing types should be obvious on who they are sent to.  
One thing to note though is that Player Briefing **overwrites** all other briefings except admin briefing.

## BRIEFING SECTIONS

Each briefing type has several different variables underneath it. 

The briefing variables are handled like this
> Situation
> > Enemy Forces  
> > Friendly Forces      

> Mission

> Execution

> Intel

> Administration

> Credits

> SMEAC 

_credits section of the briefing does not auto add advertisement for the framework unlike other common frameworks. Credit the framework you are using if you'd like._

Enemy Forces and Friendly forces go inside the Situation record in their own headers

SMEAC is a consolidated version of the briefing variables listed above. If you prefer to have your briefing in one long record, use that.

## Auto LineBreak

Briefing line breaks normally have to be done with the command `<br/>`

If you want, you can change `_autolinebreak` to true and it will automatically process actual line breaks (When you hit the enter key) to ArmA so that you can be lazy and not have to slap `<br/>` everywhere.



