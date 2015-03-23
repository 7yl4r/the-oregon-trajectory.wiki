The game is divided into sections in the /ng-modules/ directory. I'm currently calling these game screen/section directives. These modules include models, views, and controls for each "unit" of gameplay. For demonstration purposes, the "main menu" is a gameplay module. 

I know this sounds like things are way overcomplicated, but I think the benefit of being able to segment out game sections for development is worth it in this case, so hang in there and I think you'll learn to like it.

The way this all fits together is a bit odd, so I'm going to walk through the steps of creating a new game "module". Our example module will be the "youWin" module, which shows the "you win" screen.

## 1. copy a simple existing module into new dir ##
Let's copy the contents of "./ng-modules/mainMenu" into our new directory "./ng-modules/youWin"

## 2. rename files ##

## 3. rename module & change link in mainMenu.js ##

## 4. declare module in package.json for require ##

## 5. add module require() to app.js ##

## 6. modify /youWin/index.html to test your directive ##

## 7. add your directive to /index.js for inclusion in the main application ## 