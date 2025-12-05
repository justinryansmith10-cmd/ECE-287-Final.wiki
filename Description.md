## Objective 

The goal of this project was to create a basic rendition of the classic Atari game, Frogger. This game is also similar to more modern games like crossy road. Designing grid based movement and collision detection that display through a VGA port.

### Features
* Included in the Current Design
  * 8x8 Grid 
  *  Multiple Obstacles that may or may not exist based on the players current level
  * Collision detection 
  * Win Mechanic/next level

* Not Included
  * randomized obstacle generation 
  * procedural generation (borderline impossible and incredible inefficient in verilog)

### Development Plans

Ideas that we need to get a heavy grasp on to understand how to develop any game
* How to use a VGA driver to display a specific object on screen
* How to move objects around the screen

Luckily for us we are given a VGA module along with different implementations of the VGA driver. Our initial thought was to divide the screen into a grid, which yet again we were given a VGA driver implementation that divided the screen into a 4x4 grid (later updated to 8x8).

* Start by understanding exactly how this specific grid/memory based module works
* Turn one of the squares (tiles) on screen to a green color (Frog)
* Take in inputs from the DE1_SoC via the KEY[3:0] and move the Frog tile accordingly
* Develop Enemy tiles on screen that move, these are cars in the game
* Develop a Win mechanic
  * once you hit the top of the screen you win the game
  * also requires us to have the ability to update and lock to a different screen
* Add collision detection where when the car and frog tiles come into contact you lose the game
* Develop a system that jumps you into the next level
 
