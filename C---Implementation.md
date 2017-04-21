The FOW is implemented following the Tile-Based method previously explained: 

Before starting with the implementation of this method we should have a simple map be drawn using a tileset, in this case, the map is generated using Tiled. If you do not know how to generate a map and print it check [this link](http://www.cplusplus.com/forum/general/18315/) for more information. We should have somewhere in the code a container of `int` with the same dimensions as the map containing the ID of every tile on the map. 

The code will be based on the BFS method at the beginning for finding the tiles that the player can see, being the starting point the player's position (more information on how BFS works here), but we will only keep the frontier for optimization, after that, every time that the player change of tile the frontier will be updated and the container inside of the FOW class will be updated too. 

## Pillars of the implementation

* ******Generating the edge texture:****** apart of containing the translucid square we will use this for making the edge softened drawing a different section of the image depending on what the number is in the FOW array. This implies that the FOW container will not just be filled with 0, 1 and 2, we will use a number for every tile in the image, I strongly recommend to make an `enum` out of that.  

* ******Fog Of War Container:****** this is a 2D container inside the FOW class with the same dimensions as the map, for now, it will be filled with 0 if it is a black area, 1 if it is dim area and 2 if the character is currently in that place. At the time of drawing this container will be checked, depending on what number the FOW vector contains different FOW tilesets will be drawn on top.  

* ******Fog Of War Unity:****** is needed to keep track of some data of the players that are inside of the fog of war, for example, what is its frontier or what is its current position, luckily there is no need to store a pointer to the player entity, keeping track of its position will be enough.

        struct player_unity
	list<iPoint>	frontier 
	iPoint	        player_pos        

* **Algorithm:**: obviously the core algorithm for making the Fog Of War happen. 

Adding container lists to store the entities and some functions to manage them will be enough for having the pillars of the algorithm. Moreover, in this method, there are 2 different basic types of entities created, `player` and `simple_character`, the first one are those that the player can move with the keyboard while the others are considered enemies and will hide if the player is not near.  

# Implementation

--------

_In this page the steps for implementing the FOW will not be detailed explained, the way function works is a personal implementation and can be done in multiple ways,  you can check the [code (https://github.com/rogerta97/FogOfWar/tree/master/Motor2D) for viewing the functionality that I personally implemented._ 
 
--------

## Logic Behind The Algorithm

We start from the simple base code where we have a map drawn by tilesets and a simple entity created. I will use sprites of _Zelda: Link To The Past_. 

NOTE: The only thing that makes the tiles be visible or not is the id of the data of the Fog Of War. When we talk about "set" or "fill" we mean modifying the id in order to be printed in a way or in another. 


**1. Setting frontiers**

The first thing we have to do is to know where is this player inside the map. Once we know that, we should create a function that set some points as a frontier, it needs to be a closed frontier.The points that form part of the frontier and the visible area can be stored in a container and then modify the value of the fog of war data, but they can also modify the data instantly. In this documentation, we will use the shape of a circle but any shape should work too. Summing up, we must look for that: 

![](https://github.com/rogerta97/FogOfWar/blob/master/Wiki%20images/Frontier_logic.jpg?raw=true)

**2. Filling the frontier**

Once we have the frontier of the player stored somewhere it is time to fill it! This should be the result:

![](https://github.com/rogerta97/FogOfWar/blob/master/Wiki%20images/Fog_of_war_filled_logic.jpg?raw=true)

**3. Make the Update**

This is what the program will have to do every iteration, we should have an id for every part of the Fog Of War tileset, when the player moves we should identify somehow what is the direction that the player is taking and move the current points of the corresponding player. Apart from that, if some point on the map stops beeing inside the current field of view of the player we should draw an opaque texture on top of the tile in order to make it darker, it should be something like that: 

![](https://github.com/rogerta97/FogOfWar/blob/master/Wiki%20images/Fog_Moved_logic.jpg?raw=true)   

**Dont forget updating the characters visibility**

Hidding terrain is not the only thing that Fog Of War can do, it would be capable of hiding stuff when the player is not near. I would simply recommend to keep a boolean variable related to the player and change it to 'true' or 'false' for knowing if it will have to be printed or not. 

## Code Implementation Exercice

This is an exercise for loosing the fear to implement it in your games:) Mind that this is a base code of the Fog Of War and it will need to be adapted to your game. 

### TODO 1 - Adapt `Draw()` function

Before starting with the implementation we should need to adapt the 'draw()' function if 'j1Map' in order to have in count what is in the Fog of War array, in my case it will not print if the id of the Fog Of War data is 0, if it is 1 it will print an opaque rectangle above, and it will behave like normally if it is 2. 

If we have in count the enum created on FogOfWar.h instead of a 2 it will behave normally with 40, that is because after we will need to soft the edges. 

### TODO 2 --- Get Shapes as Frontiers

We have a player_unit for the fog of war that contains: 

        list<iPoint>	frontier; 

	list<iPoint>	current_points; 

	iPoint	        player_pos; 

	int		id; 

Our objective is to fill all of this data before starting with the core of the Fog Of War, it needs to be set before the system starts to update. the function for creating the player_unit and adding it to the list is already created and 'player_pos' and 'id' are already set, so: Fill the frontier list with points forming a closed frontier. 

In my personal case I made BFS from the player position until a certain radius, once there I just return the frontier and I use this technique for making the rounded shape: 

![](https://github.com/rogerta97/FogOfWar/blob/master/Wiki%20images/DeletePicks.png?raw=true)

### TODO 3 --- Fill frontiers 

In this step, we will fill the frontier, think on that when we have the frontier filled we will have all the points that the character is currently visiting. Those will be the points that will need to be moved in case that the character moves too so we can store them in the vector of `current_points` of the `player_unit` structure. I check from every tile of the frontier and I save the tiles on the right until another point of the frontier is found, in this way the algorithm works for every shape that has two points on the same 'y' height (triangles, rectangles, circles...).

-------

If we are doing it correctly in this moment we should have the frontier with the shape you decided to all filled with visible tiles, it should look like this:

![](https://github.com/rogerta97/FogOfWar/blob/master/Wiki%20images/Frontier_fill.png?raw=true)

-------

### TODO 4 --- Move the frontier

Now we will have to move the field of view of the Fog of War, the hard part of it is to actually know what are the tiles that you were visiting in the previous position and you are not visiting now, those tiles will be the ones that need to have an opaque rectangle on top. Remember that you don't just have to move each point of the `current_points` property, you also have to update the Fog Of War Data. 

If you did it well, you should have the Fog Of War already working in your program, with player beeing able to move and the system being able to hide terrains or print them darker. 

### TODO 5 --- Update the players

Now we must focus on other characters in order to print them or not. Make a function `ManageCharacters()` that checks if a simple character is visible or not, then modify the whatever needed for this action beeing able to happen. 

IMPORTANT: The visibility of the characters must not be managed by the FogOfWar class, the optimal way to do that would be just to change the bool variable inside the `simple_player_unity` and let the Entities Manager do the rest of the work. 

----------

You already have Fog Of War working in your program! But we could do some improvements... Go to optional improvements if you want to add soft edges to your system!  