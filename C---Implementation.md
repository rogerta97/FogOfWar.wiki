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

Adding container lists to store the entities and some functions to manage them will be enough for having the pillars of the algorithm. Moreover, in this method, there are 2 different basic types of entities created, `player` and `simple_character`, the first one are those that the player can move with the keyboard while the others are considered enemies and will hide if the player is not near.  

## Step by Step

--------

_In this page all the steps to follow for implementing the FOW will be explained, but how is every function working is a personal implementation and can be done in multiple ways, so it will not be explained here, you can check the [code](https://github.com/rogerta97/FogOfWar/tree/master/Motor2D) for viewing the functionality that I personally implemented._ 
 
--------

**1. We start by creating a class called FogOfWar that will be included on the current level:**

public:

    FogOfWar();      // Constructor

	void Start();  // Called when the map is beeing crated 

	void Update(); // Called when any player change its position

	~FogOfWar();   // Destructor

private:

    vector<player_unity>    players_on_fog;         // Contains the playable character

	list<iPoint>	    simple_chars;           // Contains the entities that can hide and appear 

	uint*		    data;                   // Contains the information for printing the fog of war 

At the same time, we should create functions for including player units to `players_on_fog` and `simple_chars` and initialize the data container with '0'. After the players have been included we can call `Start()`. Everything is called from the main level class so we should create a pointer to this structure `FogOfWar* fog_of_war = nullptr`, it should be initialized following this pattern: 

    fog_of_war = new FogOfWar(); 

	fog_of_war->AddPlayer(player); 

	fog_of_war->Start();

The only difference between `players_on_fog` and `simple_chars` is that the first one contains characters that can move, the other one just contain simple entities that will be drawn or not depending on the position of the players. 

**2. Starting the Fog Of War:** 

The first thing that it has to do is to get the position of every player that is on the FOW and make BFS out of its position until a certain limit, all the tiles visited will be the ones painted in the map but for being more optimal we will just keep the frontier of every player. 

Once we have the frontier we could modify it for giving it a rounded shape: 

![](https://github.com/rogerta97/FogOfWar/blob/master/Wiki%20images/DeletePicks.png)

After that, we should use an algorithm close to this one in order to modify the FOW container with 2 (visible tiles): 

     for (list<iPoint>::iterator it = new_player.frontier.begin(); it != new_player.frontier.end(); it++)
			data[(*it).y * App->map->data.width + (*it).x] = dim_clear;
	


  

