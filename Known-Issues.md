#Currently Known Issues  
###Crash when Droid Assembler is going to spawn a droid  
If you get the following message:   
`Error while running the event handler: __robotarmy__/prototypes/Squad.lua:41: attempt to index local 'newsquad' (a nil value)`  

**Workaround**:  
You may attempt to place a droid down first, and then try to use the Droid Assemblers to place them for you.


###Robot Army items not showing up in logistics networks for selection
Currently the useful droid item (Undeployed) does not show up in the logistics menus, this will be fixed on the next release.   


###FPS drops
I have tested with up to 300 droids active, my FPS was at 40/40. There are some things you can do to help your FPS and keep number of active soldiers high - reduce squad sizes. Do not intentionally spawn massive sized squads, instead spawn smaller but more numerous squads. This reduces the pathfinding load of keeping formation with their groups. I suggest squads no larger than 20. Factorio 0.13 will have much better pathfinding performance so this will become a non-issue up until many many hundreds of droids, hopefully!

**Workaround**: 
One way you can fix this yourself in the meantime is by going to the mod's config folder and editing the config.lua file there. Change "SQUAD_SIZE_MIN_BEFORE_HUNT" to 1 instead of 5. Also change "SQUAD_CHECK_RANGE" to -1 or 0. These two changes mean that any droid placed or spawned will make their own single-man squad and will instantly move to hunt nearest biter/target. They will not join squads nearby. Having these one-man squads allows you to have 500+ active droids with almost no FPS drop, compared to the 200-300 droids in squads of 5+ giving a significant FPS drop.   

###Droid Assemblers placed by Construction Bots do not operate correctly
The construction bot spawning an entity uses a different event callback (on_robot_built_entity) that I did not realize, and have not implemented. Do not expect a droid assembler to work if you place it using Construction bots or blueprints etc.   

