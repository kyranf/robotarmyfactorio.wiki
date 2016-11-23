# The Development Branch
The development branch can be found [here](https://github.com/kyranf/robotarmyfactorio/tree/Development)

The purpose of the development branch is for early-adopters and people keen on helping me test new features or bug fixes for the Robot Army mod. I will only upload reasonably stable/working code to this, so that hopefully you guys don't end up with a broken game or save. **_Just in case, I suggest you always back up your saves before applying the dev branch code updates!_**.

Information related to the Dev Branch such as documentation/explanations of major changes, features, and fixes on the current dev branch release will be provided here, as a means of helping you understand any new mechanics or points of interest while you play with the dev branch which will contain new and undocumented features.

See the [What's being developed next?](https://github.com/kyranf/robotarmyfactorio/wiki/What's-being-developed-next%3F) page for some insights as to what might be worked on next. 

## What's new in the current Dev Branch? (compared to last stable release)  

* Droid Assemblers self-limit spawning around them to max 1.5x squad hunting size to avoid run-away-spawning situations (spawning into a huge blob and making a mess)

* new config file options for squad targeting mechanisms - assembler-centered, squad-centered, or "radius clear" around assembler and then squad-centered if the radius is clear. 

* super complicated logic and automatic failure recovery for squads who have issues pathfinding or otherwise failing orders - automatic squad disbanding and recovery and joining nearby squads after retreat. 

* rebalancing of droid build times

* massive performance improvements, distributed squad AI processing across multiple game ticks instead of all at once
 


