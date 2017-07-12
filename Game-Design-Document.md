## Table of Contents
  * [Game Design](#game-design)
    * [Objective](#objective)
    * [Gameplay Mechanics](#gameplay-mechanics)
    * [Level Design](#level-design)
  * [Technical](#technical)
    * [Scenes](#scenes)
    * [Controls/Input](#controlsinput)
    * [Classes](#classessks)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### Game Design

#### Objective
[explain the goal of the game]
Place a block which is the first block in an array of blocks put in a grid in order to construct a staircase using the different types of blocks. This staircase will allow the player's avatar to continue moving up and if the staircase does not work then the player will fall off the screen and die. They will keep going until they die in order to get a high score. 

#### Gameplay Mechanics
[detail the game mechanics, do not include anything about theme/artwork]
There will be an array of blocks and you can use touch to rotate and drag blocks onto a grid and then let go to lock it into position if it is in a valid location. Every couple of seconds the staircase will go to the next location and the player will move onto the next step. There should be a sliding feature of the screen. 

#### Level Design
[describe what a typical level or puzzle would look like]
A typical level will look like a small premade staircase as the beginning and a bar on the right side of the map that tells you which blocks you will have to place next. Then you have an empty space to build your staircase. you can see the player on the leftmost step and they will slowly move to the next step. 

[Back to top ^](#)

---

### Technical

#### Scenes
* [list the different scenes/screens used in the game]
* There should be a main menu screen
* There should be a scene for the actual gameplay. 

#### Controls/Input
[describe the control scheme used in the game]
The controls will be a quick touch for rotation or drag and release for position locking. 

#### Classes/SKS
* Classes
  * [list classes needed and some basic information about required implementation]
  * Piece Class?
  * Game Scene
  * Main menu 
  *
* SKS
  * [list SKS files you will need to create]
  * Main Menu
  * Game Scene
  * Piece

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first playable build, core gameplay, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

Have all the fundamental mechanics using the touch and physics to cause the player to move and jump onto the next steps when they reach the rightmost part of their block. I also have to add the original blocks to the screen. This will be the staircase that you do not have to build. - Not completely sure how to do this so maybe a day?

The blocks need to be able to lock on as soon as you let go and if it is touching another surface. Need to have all of the buttons work and the screens to be able to change in between them. The screen has to properly scroll at specific times.
- This will all take like half a day I think.

 The array in the top of the next blocks need to be showing what the next block to drop is. There could be a timer to tell you when the character will reach the next unit of measurement and when the floor will scroll down a unit.
- This will take the other half of a day.

I need to create the different types of blocks to use and how they randomly spawn.
- This will probably take like a day maybe 2.

 If the player touches the bottom of the screen, they will die. The score will be updated as a point when the player climbs a level. 
- This might take like half a day to a day to get all the dying functionality right. A screen needs to pop up to say that you died and all of the timers for the gameplay have to pause/stop.

Tutorial which will only play on first startup where it will pause the game and darken but whatever you need to do will be lit up. 
- This is an additional feature and will be added during polish.

Have Polish where the blocks look greyed out if they cannot be placed in that position and also a animation for when the blocks are going to move down and to the left such as a light up feature. 

#### Week 1
_planing your game_
* [goals for the week]
* Day 1 is over. Worked on prototype and game design document
* Day 2
  * Design the Blocks first hopefully this day but spend Day 3 if you need to. Finished Early. Half a day Left. 
* Day 3
  * If you finished designing the blocks then work on the beginning set of steps and the player and being able to rotate the blocks and drag and drop them. Maybe let them be able to rotate and remove blocks until the maybe 4 second timer goes down. 
 Then be able to spawn a new block. If you touch outside of the block then it'll make a new block and reset the timer. Set a boolean so you can keep moving the block until timer goes down then it resets and you will create a block on next touch. 
  * Work out how the pieces get locked onto the grid. If you have time figure out how to scroll all of the blocks down and to the left. And also how to make sure that the blocks are not overlapping(what is valid). Probably wont finish this part until tomorrow.
* Day 4
  * Finish logic for valid move.
  * Design the array to hold the list of blocks that are going to be used next and have them scroll as you use up the 
    blocks.
  * Finish off the day by implementing the dying and scoring mechanics. 
  * Using the other half of the day figure out how to get the player to move and make them jump when they touch a new block.
* Day 5
  * Finish all of the above by today. 
  * If you're done work on the Tutorial

#### Week 2
_finishing a playable build_
* [goals for the week, should be finishing a playable game]

#### Week 3
* [goals for the week]

#### Week 4
* [goals for the week, should be finishing all core gameplay]

#### Week 5
_starting the polish_
* [goals for the week]

#### Week 6
_submitting to the App Store_
* [goals for the week, should be finishing the polish -- demo day on Saturday!]

[Back to top ^](#)