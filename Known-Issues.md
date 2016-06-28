#Currently Known Issues  

**Clockwork Riflebot deploy recipe from Droid Assembler is not visible/not unlocking with Military 1 Tech  **
The recipe will also disappear each time you load a save game. 
 
Can be forced unlock with:
/c game.player.force.recipes["droid-rifle-deploy"].enabled = true

The cause of this is from https://github.com/kyranf/robotarmyfactorio/blob/master/control.lua  line 363, where the "true" is typo'd as "trueas". You should fix this in your own file if you can. 

Change this: 
force.recipes["droid-rifle-deploy"].enabled=trueas

to this:
force.recipes["droid-rifle-deploy"].enabled=true




###Will be updated as reports of bugs come in from forum/mod portal. 

