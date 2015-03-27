The game is divided into sections in the /ng-modules/ directory. I'm currently calling these game modules/screen/section directives. These modules include models, views, and controls for each "unit" of gameplay. For demonstration purposes, the "main menu" is a gameplay module. 

I know this sounds like things are way overcomplicated, but I think the benefit of being able to segment out game sections for development is worth it in this case, so hang in there and I think you'll learn to like it.

## what is in a module?
Anything can be a module, but game modules can generally be thought of a "scenes". 

## how do I debug a module?
In order to debug a module without traversing the whole game to get there, you can just navigate to `localhost:8000/ng-modules/yourModuleName/` and you should get a fully loaded game at your module. 

## how do modules transition to one another?
The main controller will `show()` your module when another modules asks for it by name via an event. Likewise, in order for you to switch to another module, you do something like `$emit('switchToModule', 'main-menu')`

