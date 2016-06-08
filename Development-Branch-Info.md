# The Development Branch
The development branch can be found [here](https://github.com/kyranf/robotarmyfactorio/tree/Development)

The purpose of the development branch is for early-adopters and people keen on helping me test new features or bug fixes for the Robot Army mod. I will only upload reasonably stable/working code to this, so that hopefully you guys don't end up with a broken game or save. **_Just in case, I suggest you always back up your saves before applying the dev branch code updates!_**.

Information related to the Dev Branch such as documentation/explanations of major changes, features, and fixes on the current dev branch release will be provided here, as a means of helping you understand any new mechanics or points of interest while you play with the dev branch which will contain new and undocumented features.

## What's new in the current Dev Branch? (compared to last stable release)  

In-progress Changes from 0.1.3 to 0.1.4:
- updated to Factorio Standard Library 0.3.0 (https://github.com/Afforess/Factorio-Stdlib/releases/tag/0.3.0)  
- fixed logistics menus not showing the Battle Droid (Undeployed) item  
- added Terminator droid  
- added Rocket droid   
- terminators and rocket droids can join squads  
- added terminator dual laser sprite  
- balance changes for basic battle droid (now called Droid SMG) - added explosion resistance to help against friendly fire rocket droids  
- Droid Assemblers now spawn all types of droids  
- Droid Assemblers now spawn based on their facing.   
- Droid SMG damage increased slightly.  
- added Clockwork Riflebot, an early-game slow firing medium-long range bot.   
- Terminator ammo category changed to combat-robot-laser to take advantage of robot damage upgrade tree.  
- Clockwork rifle bot and SMG bot use the player's gun damage and shooting speed upgrades ammo category (not changed, just noted).  
- massive performance improvements, fixed droids "dancing".    
- changed SMG droid to yellow to avoid mixing up with Terminators  
- added Chunk revealing at squad's position at squad update tick rate.  
- clockwork rifle bot damage reduced to 18 per shot - scales with gun damage upgrades  
- SMG droid damage increased to 8 per shot - scales with gun damage upgrades  
- rocket bot damage increased to 100 per rocket  
- terminator lasers damage reduced slightly to 30 per shot. - scales with combat robot damage upgrades  



## Dev Branch New Features Info
### New bots
**Terminator**  
The terminator is a late-game droid capable of serious damage. These guys sprint around with augmented legs and sport dual shoulder-mounted lasers. They can handle any biter except for behemoths, when you had better get all the combat robot damage upgrades done and have at least 20 terminators before taking on a large nest!

Terminators take 10 seconds to produce at the droid assembler, so large barracks-cluster should be set-up to deploy them all at once. Otherwise you can release a slow chain of them and they will eventually meet up at the area of most resistance and fight together. 

The damage of the Terminator increases with combat robot damage research. Terminators are red, because they kick ass.  

![Terminators in action](http://images.akamai.steamusercontent.com/ugc/263834439532555404/A22F9EB489800A2041AD8039A03E40D90705A370/)


**Rocket Bot**  
The rocket bot is intended to support SMG and riflebots in mid-game combat against large biters/spitters and large worms. The rocket bot has a long range, slow firing, small-radius, and high damage rocket attack. The rocket bot can cause friendly fire, so do not build too many of them. It is advised to make mixed squads of SMG/Rifle and rocket bots, for protection of the rocket bots but also because they work well together. Rocket bots may be executed by friendly droids who take rocket splash damage, so watch the fun unravel! 

The rocket bot is blue, because he feels a little "blue" for being such a team-killer...

![Rocket Bot in action](http://images.akamai.steamusercontent.com/ugc/263834439533620522/B80DF815A32D106117FDF695E558142D15000A1C/)


**Clockwork Riflebot**    
The slow green droid with a rifle is the new Clockwork Riflebot - an early game troop you can use as a very capable yet cheap stand-off and skirmishing force. They are very low-tech, and require only green circuits, gears, and copper plates. Imagine a brass clockwork soldier that's kind of slow and shitty, but is deadly accurate and despite being slow in fire rate, packs a punch that one-hit kills early game biters. 

In small groups placed around your base (assuming min squad size to hunt is set to something other than 1!) to supplement turrets (they have infinite ammo remember!), they can easily fend off biter raids and will slowly self-heal as with all droids. The clockwork riflebot scales into the mid-game by taking advantage of the gun bullet damage and fire rate research along with the player's SMG. (In fact, the SMG battle droids will also use these same bonuses.) 

![Clockwork Riflebot in action](http://images.akamai.steamusercontent.com/ugc/257082843855826007/48E6A70EC1B3162AD87C8C914077400C4CB2C8C5/)





### Droid Assembler can now spawn in all 4 directions  
The droid assembler can now spawn droids in whatever direction the building is facing (the pipes arrows show the facing). The spawn pattern and behaviour of the units has been adjusted a bit so they shouldn't overlap or get stuck, though it could still happen.   

The droid assembler can select all 4 types of bots recipes, and spawn them.


### Squads reveal map chunks they occupy
As squads adventure into the darkness to fight the biter hordes, they reveal the area they are in so that the players who are on the same force as them can keep track of their progress and see how they are going by examining the map.  
See image below, showing a chain of squads of 5-6 droids going out into unexplored area, and their area is revealed, while my player marker is down in the base where the barracks are spawning more reinforcements. 
![Squads reveal chunks](http://images.akamai.steamusercontent.com/ugc/257082843856064807/1FE8C81F27FF3C7F601DDB888CE16DCD04AF33CC/)

