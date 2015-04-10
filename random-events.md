This is a list of random events which might get implemented

# ideas
## The Good
These benefit the player
* EVAs for random debris/samples to collect (mini game?)

## The Bad
These are mostly non-game-ending inconveniences (except in extreme cases)
* solar flares
* maintenance requiring parts/EVAs
* collision avoidance (throw a probability of collision at them and have them make a decision)

## The Ugly
These events are likely to ruin your day and you will not go to space today.
* Micrometeoroid

## Neutral
* signals from Earth chronicling the passage of time & exponential advance of technology while you're away 

# Events in Detail

## Implemented (in game)

### asteroid encounter
asteroid encounters function like hunting in the oregon trail. The player will prospect, mine, and refine regolith in order to produce fuel (maybe money for now, and other resources later).

![ast](https://raw.githubusercontent.com/7yl4r/the-oregon-trajectory/master/assets/sprites/asteroids/0.png)

TODO

### space-station encounter
These stations act like trading posts, offering the player a trade (or a few). Though the trade can involve money, these do not act a shop; the player must take one of the proposals or leave. These proposals should probably involve offering food to the player because 1) the stations are large enough to have hydroponics setups, 2) we don't have any other logical way to get food to the player between shops.

![station](https://raw.githubusercontent.com/7yl4r/the-oregon-trajectory/master/assets/sprites/randomStation/4.png)

TODO

### space-debris encounter
Player encounters debris and must decide what to do: 1) avoid 2) rendezvous 3) ignore. 

* Avoid: costs fuel but ensures nothing bad will happen
* rendezvous: costs more fuel than avoiding. has high chance of recovering something of value, has low chance of collision or other bad things.
* ignore: no cost, has small chance of minor collision, very small chance of catastrophic collision.

![debris](https://raw.githubusercontent.com/7yl4r/the-oregon-trajectory/master/assets/sprites/debris-satellite.png)
#### On Detection: 
your sensors indicate a near pass with some space debris incoming!

```html
        <ul>
            <li>differential velocity: {{debrisCtrl.debrisVelocity}}m/s</li>
            <li>nearest encounter: {{debrisCtrl.debrisIntersectDistance}}m</li>

            <li>cross-sectional area: {{debrisCtrl.debrisSize}}m</li>
            <li>object density: {{debrisCtrl.debrisDensity}}kg/L</li>
        </ul>
        What would you like to do?
        <ul>
            <li><button class="btn btn-inverse" ng-click="debrisCtrl.harvest()">
                match velocity and search the debris (fuel cost: {{debrisCtrl.rendevousCost}})
            </button></li>
            <li><button class="btn btn-inverse" ng-click="debrisCtrl.avoid()">
                deviate course to be sure to avoid the debris (fuel cost: {{debrisCtrl.avoidCost}})
            </button></li>
            <li><button class="btn btn-inverse" ng-click="debrisCtrl.ignore()">
                ignore the debris and continue on course
            </button></li>
        </ul>
```

(note: cost to avoid/rendezvous depend on dv & distance)

#### On Safe Encounter
This appears to be the remains of communications satellite.
The old technology is not much of use to you here, but there is a small amount of fuel on board.

(note: amount of fuel depends on size, density of debris)

#### On Collision
Plink! The crew falls silent, each wondering if they had imagined the sound. It is the sound of an astronaut's nightmare, the metallic ping as something... Clank! This time it was unmistakable, something has just struck your ship's hull. High velocity collisions can slice through ship hulls like butter. You have gotten very lucky this time though, it seems. The crew remains on edge for the next hour, but further inspection shows no damage to your ship.

## More:
### Hubble Encounter
![hubble](https://cloud.githubusercontent.com/assets/11733336/7083534/c4da90aa-df28-11e4-8bfe-a1417606ec79.png)
context: only when in Earth orbit
