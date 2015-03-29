This outlines how the game logic should work with regard to consumables and random event modifiers. (like food & health in The Oregon Trail) 
These are the variables which we carry through the game to modify random events, "cost" of actions, resource-use per tick, and chance of success for various actions. 

# v1.0.0
Version 1 gameplay gives a basis upon which to add further complexity.

Resources are:
* fuel - used for maneuvers, accelerating, impact avoidance
* health - aggregate of mental & physical, primarily focused around psychology, radiation, food/water. Keep it simple for v1!
* rations - health goes down fast if you run out

starting modifiers:
You're limited by the mass you can take on your ship initially, later you can trade what you take.
* amount of radiation shielding (permanent, no trading later!) decreases chance of random health drops
* amount of fuel - consumed in maneuvers, trade-able
* rations - consumed constantly, trade-able



# future add-ons
additional complexity to be added post-v1.0.0

## Consumable resources (aka food, clothes)
* take a page out of Fallout and have rad pills (radiation is the new dysentery)
* psychology factor (you only brought 3 songs to listen to for 5 years)
* energy
* heat
* fuel for EVAs (used for repairs and the debris collection mini game)
* fuel for maneuvers or impact avoidance
* Life Support stuff? backup O2 if life support breaks, etc...

## spare parts (things which break)
* life support system
* water-recycle system
* engines
* solar panels
* heat radiators (the ones that reduce heat and the ones that create it. =P)
* fuel tanks

## starting options & modifiers
### ship modifiers (kind of like # of oxen)
* choose among rockets w/ different payloads (larger payloads cost more money). Then need to balance between your monetary budget and available supplies to take with you on the trip.
* choose among rockets w/ different initial thrust-to-weight ratio. this modifies chances of effective maneuvers.
* How protected are you from radiation? (you and your electronics; you get sick or solar flares break random things)
* Quality of your spacecraft - probability of things breaking
* Entertainment - increases payload, decreases psych (sanity) cost per tick
* Quality communication to Earth - decreases psych (sanity) cost per tick, helps figure out maneuver node stuff

### crew / player modifiers (like choosing banker/farmer/etc)
Modifiers could be just for you, or each crew member could bring in modifiers.
* personality types - rich, mentally unstable guy vs monk vs robot vs engineer
* "species/race" - puny humans, homo evolutis, machine intelligences only