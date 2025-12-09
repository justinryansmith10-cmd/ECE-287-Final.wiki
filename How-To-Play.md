## How to Play Frogger

***
This is a brief guide on how to play our fully function game. Using Intel's Quartus Prime software you are able to load our project onto an FPGA Board

***
### Player Controls

| DE1-SoC Input | Function                  |
| ------------- | ------------------------- |
| **KEY0**      | Move Down                 |
| **KEY1**      | Move Right                |
| **KEY2**      | Move Up                   |
| **KEY3**      | Move Left                 |
| **SW1**       | Reset Game                |
***
### Player (you) Goal
The Goal of the player is to use the KEY inputs to navigate the green square on screen up to the top. You must avoid all objects on screen they will change color as you progress through the levels. You can refer to the following video as a quick demonstration on what it looks like to play our Game. 
[Quick Demo of level 0, and some mechanics](https://youtu.be/o7XP3lyYTDk)

***

### Enemy Types

* Enemy tiles are any non-green tile on screen they are obvious and are different then the background
* Moving Enemy's can be going in any direction
* Stationary Enemy's you have to avoid these as they are a pseudo version of the logs and water from the original version
  * Good news is the logs and water do not move
***

### Reset

Once you have won or lost you can then use SW[1] to reset the game this will bring you back to level 0. 