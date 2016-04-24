#Currently Known Issues  
##Crash when Droid Assembler is going to spawn a droid  
If you get the following message:   
`Error while running the event handler: __robotarmy__/prototypes/Squad.lua:41: attempt to index local 'newsquad' (a nil value)`  


###Workaround:  
You may attempt to place a droid down first, and then try to use the Droid Assemblers to place them for you.


##Robot Army items not showing up in logistics networks for selection

##Droid Assemblers placed by Construction Bots do not operate correctly
This is a bug caused by me not using the on_robot_built_entity event callback, sorry! This will be fixed.
