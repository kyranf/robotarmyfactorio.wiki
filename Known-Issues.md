#Known issues for 0.3.3
 - none yet

#Old known issues for 0.3.2
- There is a crash/error caused by a bad input to the factorio util function for getting distance. This happens rarely. 

#Old known Issues for 0.2.3
-Retreat size is broken - global settings module will not overwrite it correctly, code still uses whatever value is set in config.lua file. 

-flying bots are affected by transport belts and will not path over walls :(



#Old Known Issues for 0.2.2
`Error while running the event handler: __robotarmy__/robolib/Squad.lua:105: LuaUnitGroup doesn't contain key surface.`  
This means you aren't running a recent version of Factorio. Update your game to AT LEAST Factorio v0.13.14, as this is when they introduced the ability to access a LuaUnitGroup's Surface parameter, which if it's missing, means you have an old version (where the parameter doesn't exist).


#Old Known issues for 0.2.0  
**Crash when placing rally point without first having placed any droids**  
The code that rallies squads doesn't check that your squad table is empty or not before trying to use it. This causes a crash. Do not place a rally point down until there has been at least one droid placed.

**Unknown crashes can still happen**  
Actual game crash bug reports should go to the Factorio Forums in the bug report section, make sure to include the log and whatever save you can, that is as close to the crash event as possible.

#Old Known Issues for 0.1.44
- None, will update as I get reports.



#Old Known Issues for 0.1.43      
**Mod fails to load in Factorio 0.13.5**  
- Until I release v0.1.44 you guys can fix your games by deleting lines 234 to 253 in the control.lua file of my mod (the entire on_load () function). I will release a hot-fix soon.


#Old Known Issues for 0.1.42  

- loot chest cannot be placed again after you place it the first time. this is because the first chest is still there but it's "invalid" so the new one can't take its place (with the existing code anyway). This is fixed in the next release.
- if loot chest is invalid, squads trying to put artifacts into it will also cause a crash. This is fixed in the next release. 



#Old Known Issues for 0.1.41  
**Clockwork Riflebot deploy recipe from Droid Assembler is not visible/not unlocking with Military 1 Tech**  
The recipe will also disappear each time you load a save game. 
 
Can be forced unlock with:
/c game.player.force.recipes["droid-rifle-deploy"].enabled = true

The cause of this is from https://github.com/kyranf/robotarmyfactorio/blob/master/control.lua  line 363, where the "true" is typo'd as "trueas". You should fix this in your own file if you can. 

Change this: 
force.recipes["droid-rifle-deploy"].enabled=trueas

to this:
force.recipes["droid-rifle-deploy"].enabled=true




**Droids spawned by assemblers eventually fail to join squads - making their own, or disbanding and wandering**  

It has been reported (and reproduced) that if a droid assembler is slowly deploying droids (like manufacturing a clockwork bot and directly inserting into a droid assembler) then eventually the squad joining mechanic seems to break, and they begin to form their own squad rather than joining the one right next to them. Another issue possibly related to this breakdown is droids disbanding from squads and just wandering around idle.

The best work-around I can come up with at the moment until I patch this behaviour is try to deploy droids in batches, or at least deploy them much faster than a single assembling machine can produce a clockwork riflebot. If you deploy large amounts of bots they are more likely to join up properly. Fixing ones that are wandering or in singular squads in the depolyment area is simple - pick them up and re-deploy either by hand or in the droid assembler again. 


###Will be updated as reports of bugs come in from forum/mod portal. 

