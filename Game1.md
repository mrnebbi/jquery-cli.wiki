Initial gaming concepts and stuff. Just brain storming

## Basics & Connecting
Game1 is a local game (no server required). You initiate the game with the command:
`Connect Game1`
This added the games functions to the standard command line. You could type `help` now to see all the new commands!

At this point you need to start a new game. This is not coded yet but I've been creatively thinking `start game1` might be a good command. 

## Game concepts
_none of this is coded just throwing out ideas_

### The Map
The Map is represented by a x,y(,z?) co-ordinate system. 
Each co-ordinate location has a number of properties associated with it:
_details to follow_
* Forest
* Hills
* River
* Path
* House
* Pub
* Church....

Need to workout how best to store this. Javascript doesn't seem to handle multi-dimensional arrays very nicely _(at least not the way I'm used to in VB)_. 
Maybe:

    MAP[x][y] = {'type': 'forest', 
                 'altitude':100, 
                 'items':[item1, item2, item3], 
                 'people':[person1, person2, person3], 
                 'creatures':[creature1, creature2, creature3],
                 ...and so on...
                };

_Is that right?_

### The Commands
Vague idea of what the basic command might be:
sources of insperation:
1. http://www.livinginternet.com/d/du_cmd.htm
2. https://genesismud.org/pages/guide2
3. https://dwwiki.mooo.com/wiki/Commands

* attack [object]
* collect [object]
* drop [object]
* equip [object]
* give [object]
* go [direction: north, south, east, west] - _coded_.
* look [object / map] - _outline coded_
* open [object]
* say [something]

### Backpack
Contains collected items which are not equipped _(equipt?.. goes on a google hunt)_

### 

### The Quests
You first quest, as all good travelers know, is to the Pub! (Order 6 pints before the world ends!)
Here you might pick up a trustworthy traveling companions or be given a quest. 

##??