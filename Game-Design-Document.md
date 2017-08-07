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

---

### Game Design

#### Objective
Place a block which is the first block in an array of blocks put in a grid in order to construct a staircase using the different types of blocks. This staircase will allow the player's avatar to continue moving up and if the staircase does not work then the player will fall off the screen and die. They will keep going until they die in order to get a high score. 

#### Gameplay Mechanics
There will be an array of blocks and you can use touch to rotate and drag blocks onto a grid and then let go to lock it into position if it is in a valid location. Every couple of seconds the staircase will go to the next location and the player will move onto the next step. There should be a sliding feature of the screen. 

#### Level Design
A typical level will look like a small premade staircase as the beginning and a bar on the right side of the map that tells you which blocks you will have to place next. Then you have an empty space to build your staircase. you can see the player on the leftmost step and they will slowly move to the next step. 

[Back to top ^](#)

---

### Technical

#### Scenes
* There should be a main menu screen
* There should be a scene for the actual gameplay. 

#### Controls/Input
The controls will be a touch for rotation or drag and release for position locking. 

#### Classes/SKS
* Classes
  * Piece Class that keeps track of different pieces and how they can change such as rotation.
  * Game Scene that creates the logic for the game and all of the code connections.
  * Main menu code connections and actions set for elements in the main menu screen.
  * Grid Class that keeps track of the position of the cells and putting the cells onto the grid and the scrolling of the 
pieces.
  * Cell Class that makes basic cells that fill up the grid. 
  * ArrayNode Class that handles the array that holds the next pieces that the player must place.
  * Tutorial Class
  * Settings
* SKS
  * Main Menu
  * Game Scene
  * Piece
  * Cell
  * Tutorial
  * Settings

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first playable build, core gameplay, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

[Completed] I  have to add the original blocks to the screen. This will be the staircase that you do not have to build.

The blocks need to be able to lock on as soon as you let go and if it is touching another surface. Need to have all of the buttons work and the screens to be able to change in between them.

The screen has to properly scroll at specific times.

[Completed] I need to create the different types of blocks to use and how they randomly spawn.

Have all the fundamental mechanics using the touch and physics to cause the player to move and jump onto the next steps when they reach the rightmost part of their block.

If the player touches the bottom of the screen, they will die. The score will be updated as a point when the player climbs a level. Get all the dying functionality right. A screen needs to pop up to say that you died and all of the timers for the gameplay have to pause/stop.

The array in the top of the next blocks need to be showing what the next block to drop is. There could be a timer to tell you when the character will reach the next unit of measurement and when the floor will scroll down a unit.

#### Week 1
_planing your game_
* [Completed] Day 1 is over. Worked on prototype and game design document
* [Completed] Day 2
  * Design the Blocks first hopefully this day but spend Day 3 if you need to. Finished Early. Half a day Left. 
* [Completed] Day 3
  * If you finished designing the blocks then work on the beginning set of steps and the player and being able to rotate the blocks and drag and drop them. Then be able to spawn a new block. Spawn a new block after the player sets down the block. If you cannot place the block in a certain position then you can still move it until it moves into a valid spot. If they touch outside of the grid area then the block will rotate. 
* [Completed] Day 4
  * Work out how the pieces get locked onto the grid. (6 hours)
  * ReDesign the Mechanics. (1 hour)
* [Completed] Day 5
  * Finish off the Mechanics. (2 hours)
  * How to make sure that the blocks are not overlapping(blocks must not go over the edge and they must not be occupied already). (2 hours)
  * Figure out how to scroll all of the blocks down and to the left. (1 hour)
  * Implement the dying and scoring mechanics. (30 mins)

#### Week 2
_finishing a playable build_
* [Completed] Day 1
  * Implement scoring and fix bug when placing blocks at the top (2 hours)
  * Design the array to hold the list of blocks that are going to be used next and have them scroll as you use up the blocks.(3 hours 30 mins)
* [Completed] Day 2
  * [Completed] Make it so that it just scrolls and the player doesn't move horizontally.(2 hours)
  * [No Longer Necessary] When the player gets to the middle column, the game will pause and put them on the left side of the map again.(3 hours?)
  * [Completed] Fix Valid block logic so that it needs at least one block under it in order to be placed.(2 hours)
  * [Completed] Create a main menu scene(1 hour)
* [Completed] Day 3
  * [Completed] Adjust the blocks so that they get placed in the correct position while the screen is sliding.(7 hours)
* [Completed] Day 4
  * [Completed]Make the hero jump to the next block and keep the same position(7 hours).
* [Completed] Day 5 
  * [Completed] Have there be a spawned special block sometimes on the right side of the map that will allow the player to jump up and to the right. And you can save this move in order to use it jump higher a bit so they can overcome two height blocks.(2 hours) 

#### Week 3
* [Completed] Day 1
  * Work on Demonstrating Death.(2 hours)
  * Work on Demonstrating Block Placement and Score.(3 hours)
* [Completed] Day 2
  * Finish demonstrating block placement and score.(1 hour)
  * Work on Showing the array of blocks with animations.(2 hours)
  * Demonstrate The rotate Area.(1 hour)
* [Completed] Day 3
  * Change the Rotate function to be just a second tap while already holding the screen.(2 hours)
  * Change the tutorial for the rotate function.(1 hour)
  * Add the rotating and touch gestures to the tutorial.(2 hours)
  * Add the cleared filled row method and add the double jump mechanic.(2 hours)
* [Completed] Day 4
  * Add the tutorial for the double jump mechanic.(2 hours)
* [Completed] Day 5
  * Add Banner advert on main Menu.
  * Add Interstitial after 1/10 of every game.

#### Week 4
* [Completed] Day 1
  * [Completed] Fix up the tutorial(3 hours)
  * [Completed] Design the blocks(2 hours).
  * [Completed] Have the blocks look lit up if they can be placed in that position(2 hours?)
* [Completed] Day 2
  * [Completed] Be Able to Buy out of ads.(2 hours)
  * [Completed] Design the block background(3 hours)
* [Completed] Day 3
  * [Completed] Create a settings scene.(1 hour)
  * [Completed] Design the Hero(2 hours).
  * [Completed] Design the Icon/Logo(2 hours).
* [Completed] Day 4
  * [Completed] Design the new arrayNode and have it scroll.
  * [Completed] Allow people to put their own music on while they play(1 hour).
  * [Completed] Allow people to turn off the in-game Sound if they want(1 hours).
* [Completed] Day 5 
  * [Completed] Did something

#### Week 5
* [Completed] Day 1
  * [Completed] Fix the Bug In tutorial (1.5 hour).
  * [Completed] Design the Menus(2.5 hours).
  * [Completed] Design the Buttons(2 hours)
  * [Completed] Add an animation that tells you when you have a double jump(1 hour).
* Day 2 
  * Make it so that the ads that get shown are correct.(2 hours).
  * Submit to App Store(5 hours).
* Day 3
  * Add an explosion to the blocks that disappear in the bottom. Make it coincide with the player jumping it will make it cool.(10 hour)
  * If they're hit by the explosion they get sent flying off the map.(3 hours).
* Day 4 & 5
  * Work on apps track and do Makestagram
  


[Back to top ^](#)