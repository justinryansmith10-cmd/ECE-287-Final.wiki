# Problem Description

The goal of this project was to design and implement a fully functioning version of the classic Atari game **Frogger** using verilog and implement the hardware design onto a DE1_SoC FPGA board. Using a VGA display output and using the KEY pushbuttons as player input. The core object was to take in the typical game development language and implement it into a hardware description language. 

Our implementation required designing:

* A controllable frog character
* Obstacle/cars that move in any direction across the screen
* Win/lose states
* Multiple levels with semi increasing difficulty
* VGA drawing

This system correctly runs on hardware containing a 50 MHz clock with no other software needed.
***

# Background Info

## What is Frogger

Frogger is a game where the player controls a frog across and through multiple levels containing many different kinds of obstacles such as:

* Logs on a moving river
* Cars on busy streets
* Around trees 

The goal of each level is to get to the end without coming into contact with any of the obstacles on each level. Once the player has reached the top of the screen without colliding with an obstacle the player then progresses to the next level. Once the frog has gotten through all of the levels the player has won the game! 

## How to Use The VGA Module provided

We were provided with a VGA driver and a memory based module that greatly helped us with designing our game. Our provided module did the following:

* Divided the screen into 4x4 or 16 different squares or tiles
* The tiles corresponded to groupings of pixels on screen
* These pixels were passed to the VGA Driver which then colored them via a given RGB color

## Our Design

The basic idea of our game or any game is to "Set Locations --> Draw --> Take Input --> Update Locations --> back to Draw" repeat until some win condition is hit. 

+----------------------------------------------------------+
|                        Top Module                        |
|                                                          |
|  +----------------+   +----------------+   +------------+|
|  | Input Handler  | → |   Game Logic   | → | VGA Driver ||
|  +----------------+   +----------------+   +------------+|
|          ↑                  ↑    ↓                     ||
|      Buttons/SW        Registers, FSMs        Pixel Output|
+----------------------------------------------------------+
