Welcome to the elementsBoard wiki!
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

The goal of the game is to put a chosen element into its correct place on the board.  the player will pick a starting element and will have to navigate to the place by a series of transformations. map will be randomly populated with "obstacle elements".

#### Gameplay Mechanics

player starts in bottom left corner of the board and can move to adjacent squares (adjacent = shares an edge, corner connections do not count). when an element is moved to an adjacent square, it becomes the element that it supports - the element in the square it moved from will remain the same.  there will be a "damage all elements" button that will remove from the board any element which is adjacent to the element that damages it. 

Supporting interactions:
* wood & fire = Fire + 1
* fire & earth = earth + 1
* earth & metal = metal + 1
* metal & water = water + 1
* water & wood = wood + 1

Damaging interactions:
* wood & earth = earth - 1
* fire & metal = metal - 1
* earth & water = water - 1
* metal & wood = wood - 1
* water & fire = fire - 1

#### Level Design
* each time the user restarts the game, a new board will be generated
* board will be same size each time, but have a different set of beginning obstacles

[Back to top ^](#)

---

### Technical

#### Scenes
* gameScene

#### Controls/Input
* dragging to move element from one cell to another
* remove button to damage all elements

#### Classes/SKS
* Classes
  * grid
  * elements
* SKS
  * gamescene

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first playable build, core gameplay, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

##### making the board
* very first step is making the board - use code from conway's game of life
* use a texture first (later make the board programmatically) and then designate the x and y coordinates of the centers of each cell.  
*these centers, numbered 1-n (n being total number of cells) starting from bottom left and moving right in a snake formation, are the n locations where user can move elements
* its important that each cell get its own variable, and that somehow each cell is related positionally to one another


##### adding user input - placing elements onto board
* need a board and user ability to add elements to the board
* first make a 3x3 grid and add the ability for the user to add elements to the grid
* when user adds an element to an empty cell, that cell is now filled with that element

###### setting up core gameplay
* user may only add to bottom left cell of board
* when user drags element in cell to adjacent cell, cell becomes supported element
* game is complete when element in top right cell matches starting element

##### challenge mechanics
* randomly generated elements on starting grid that complicate user's decisions

#### Week 1
_planing your game_

##### days 1 & 2
* build first version of game (see original design doc)

##### day 3
* 2 hours - finish first version (complete)
* 4 hours - brainstorm second version (complete)
* 2 hours - study conway's game of life (complete)


##### day 4
* 1 hours - implement 3 x 3 grid, code connections (complete)
* 3 hours - study conway's game of life (complete)
* 1 hours -  buid a step sequence simulator (complete)
* 1 hours - edit design document & update time estimates for week 1
* 1 hour - learn how to loop through a grid and detect status of neighbors


##### day 5
3 hours
create a 7 x 7 grid 
2 hours
basic neighborcell function
2 hours
advance turn function - can use step sequence button from conway's:
changes board based on current cells that are filled - if a cell is filled,
then its "neighboring cells" also become filled - just use same color for this step

by end of day: be able to click on a square in a 7 x 7 grid, fill that square with red, hit a "advance turn button" and have the squares surrounding the filled cell become filled, hit the "advance turn" button again, and have the cells adjacent to all filled cells now become filled.



#### Week 2

by end of day 1: 
have cells that are already filled and next two 2 or more filled cells become unfilled

by end of day 2:
have cells next to a filled cell become a different color from the color of the filled cell.

##### Monday
* 3 hours - implement ability for a square that is showing to detect whether the squares next to it are showing or hidden
* 3 hours - implement a perpetually running simulator
* 1 hour - revisit design document
* by end of day - have a version of conway's game of life with squares and colors


##### Tuesday
* 1.5 hours - brainstorm possibility of AI "opponent" - compare to just having randomly generated obstacles
* 3 hours - logic of detecting element status of adjacent cell
* 30 min - implement "damage all elements" button using logic
* 3 hours - randomly generate obstacles on starting grid OR implement AI opponent

##### Wednesday
* 1 hour
* 2 hour

##### Thursday
* 1 hour
* 2 hour

##### Friday
* 1 hour
* 2 hour


#### Week 3
* [goals for the week]
* focus on art this week 
* add textures for each of the elementals 
* find graphical representations for each elements
* implement textures - put pictures of elements on top of circles of corresponding colors
* user testing

#### Week 4
_starting the polish_
* [goals for the week, should be finishing all core gameplay]
* changes based on user testing
* more user testing
* apple developer account
* submit to app store

#### Week 5

_submitting to the App Store_
* read initial feedback on app store
* plan marketing strategy/pitch/elevator speech

[Back to top ^](#)