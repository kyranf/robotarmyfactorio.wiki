#Currently Known Issues  
###Crash when Droid Assembler is going to spawn a droid  
If you get the following message:   
`Error while running the event handler: __robotarmy__/prototypes/Squad.lua:41: attempt to index local 'newsquad' (a nil value)`  

**Workaround**:  
You may attempt to place a droid down first, and then try to use the Droid Assemblers to place them for you.


###Robot Army items not showing up in logistics networks for selection
Currently the useful droid item (Undeployed) does not show up in the logistics menus, this will be fixed on the next release.   

###Droid Assemblers placed by Construction Bots do not operate correctly
This is a bug caused by me not using the on_robot_built_entity event callback, sorry! This will be fixed.  

###FPS drops
I have tested with up to 300 droids active, my FPS was at 40/40. There are some things you can do to help your FPS and keep number of active soldiers high - reduce squad sizes. Do not intentionally spawn massive sized squads, instead spawn smaller but more numerous squads. This reduces the pathfinding load of keeping formation with their groups. I suggest squads no larger than 20. Factorio 0.13 will have much better pathfinding performance so this will become a non-issue up until many many hundreds of droids, hopefully!    

###Droid assemblers places by construction bots do not operate correctly
The construction bot spawning an entity uses a different event callback that I did not realize, and have not implemented. Do not expect a droid assembler to work if you place it using Construction bots or blueprints etc.   

