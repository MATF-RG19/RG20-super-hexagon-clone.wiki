# Super Hexagon Clone Wiki

Game which will (hopefully) be implemented here is a simplified clone of the famous [Super Hexagon](https://youtu.be/5mDjFdetU28?list=TLPQMTUxMTIwMTmZM8RhUJsiYg) game.

## Week 1

Main focus was setting up the makefile, since this project is going to implemented on OS X, some flags were different.

There are not screenshots in this phase.

## Week 2 

Main focus was just trying out the basic commands and running the file to see if it's going to have an output to the screen

Current screen state:
![Screenshot 1](https://i.postimg.cc/7Z0Ckf0f/Screenshot-2019-11-23-at-20-15-35.png)

## Week 3

Main focus was on:
 - Registering key input
 - Drawing actual Hexagon
 - Making first version of the continous animation

Current state of the program is a hexagon which can scale down to zero when a key is pressed. Screenshot:
![Screenshot 2](https://i.postimg.cc/QMGMmTV9/Screenshot-2019-11-30-at-22-17-53.png)

## Week 4

Main focus was on:
 - Making an animation of a Hexagon
 - Drawing multiple Hexagons
 - Registering input for the translation and the rotation
 - Slightly distorting FOV

Current state of the program is a screen with multiple hexagons which can be rotated left or right depending on the key input, and are slowly being scaled down. Screenshot:
![Screenshot 3](https://i.postimg.cc/vHK9QC2K/Screenshot-2019-12-06-at-12-53-27.png)

## Week 5
Main focus was on:
- Making hexagon regeneration
- Refining hexagon rotation
- Adding random edge removal
- Adding first version of the agent

Current state of the program is a screen with multiple hexagons which can be rotated left or right depending on the key input, and are slowly being scaled down until they reach a certain point. After reaching that point hexagons are rescaled. 
Each hexagon has one edge randomly removed on each rescale in order to have pseudo-random obstacle generation. Also, there is an agent fixed in the middle of the screen. 

Main things left to be finished are more refined random edge removal (in order not to have impassable hexagons, if they are regenerated too close to each other) and implementation of the collision detection. Screenshot: 
![Screenshot 1](https://i.postimg.cc/rwWbrQWQ/Screenshot-2019-12-15-at-23-38-28.png)

## Week 6
Main focus was on:
- Improving edge removal
- Implementation collision detection
- Addition of the textures
- Addition of the text display
- Code refactoring
- Bug fixes

Current state of the program is a finished game where you have 3 lives, and the goal is to stay alive as long as possible. After you lose, proper Game Over screen is displayed.

Textures were used to implement the Game Over screen, and to color the agent. Other objects were colored using [this](https://www.schemecolor.com/pastel-infinity-stones.php) color palette. 

Code which is used for managing the textures is mostly reused code from faculty classes. See [this link](http://www.matf.bg.ac.rs/p/rastko-djordjevic/cas/2805/cas-7/) for more info.

Random edge removal is working correctly and is not making the impassable hexagons. But there are some situations where passing the hexagons could prove difficult, most likely because they are at the minimum safe distance and the openings are too far apart. 

Score is represented as a number of hexagons you successfully passed until now (including the hexagons you collided with, if you have any lives left).

Default light mode is flat, and that is done on purpose, since it gives the game a nice pseudo-3D look. It can be changed to smooth from inside the game.

Screenshot (Gameplay): 
![Screenshot1](https://i.postimg.cc/sxLH2HCv/Screenshot-2019-12-28-at-11-57-36.png)

Screenshot (Gameplay): 
![Screenshot1](https://i.postimg.cc/hGFjmK10/Screenshot-2019-12-28-at-12-00-49.png)

Screenshot (Game Over):
![Screenshot1](https://i.postimg.cc/D0mFDNcZ/Screenshot-2019-12-28-at-12-01-40.png)
