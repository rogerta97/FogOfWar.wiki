## Tile-Based FOW

In some cases, games are made using tilesets, that means that the thing drawn will be made up of small squares, each one will have an ID corresponding to the tileset used. 

![](https://github.com/rogerta97/FogOfWar/blob/master/Wiki%20images/F5Lzo.png?raw=true)

For implementing that FOW we just have to keep track of what is happening in every tile at every moment of the game, it's normally made with a 2D container of the same dimensions of the map that will be filled with 0, 1 or 2 depending on if it's clear, dim, or black. 

The only thing to do is to know where players are, what the radius of the FOW is and paint that zone. Then, at the time of drawing each tile, we just have to look on what is the number in the FOW container, then do whatever is needed for the game (hide enemies, draw different tiles...).

It may sound easy until this point but have in mind that this way does not remove jagged edges (not softened ones), so the algorithm will grow on complexity if we want the tiles to be softer, despite all of that it will make a great difference since we do not want that: 

![](https://github.com/rogerta97/FogOfWar/blob/master/Wiki%20images/lOunb.png?raw=true)

We want this:

![](https://github.com/rogerta97/FogOfWar/blob/master/Wiki%20images/E0DP3.png?raw=true)

There are a lot of ways of programming that, once better than others, for example: 

 1. We could draw different pixel colors depending on where is the player and where the black area starts. 
 2. We could also change the color depending on the tile's position.
 3. We could generate a tileset with all borders and corners softened and then apply them when they are needed.  

### Advantages 

* Just one container for the FOW need to be created, regardless of what the number of players is. 
* Adjusting the radius is just changing a parameter, everything will work equally. 
* The programmer knows exactly what tiles are beeing visited without any extra calculations. (good for hiding stuff) 
* Better for lighting effects. 

### Drawbacks

* The jagged edges are not solved.
* Keep track of what is the frontier for every player at every moment. 
* ITERATIONS!  

## Using a PNG

-----------

_This documentation explains theoretically how this method is implemented since it is just an alternative and it is not the one beeing used in the solution archive, the theory is based on the documentation linked below. Visit [this link](http://stackoverflow.com/questions/13654753/sdl-drawing-negative-circles-fog-of-war) to get a more detailed explanation on that method and some code examples._   

-----------

This method consists of using a png with a circle on it, the area of that circle will be the field of view that the FOW has, let's see the process more detailed: 

Before starting with the implementation we must have the map drawn, it does not care how it is drawn (using an image or tilesets). This is how the program should look at the beginning.

![](https://github.com/rogerta97/FogOfWar/blob/master/Wiki%20images/UhpUh.png?raw=true)

The first thing to do is to draw a big surface overlapping with the map, if we do it correctly we should see the screen with the color of the rectangle you just have drawn and nothing else. After that we should create a 32x32 circle like the one below, it is important to keep in mind the color of the outer part of the circle, it has to be the same than the rectangle overlapping the map. 

![](https://github.com/rogerta97/FogOfWar/blob/master/Wiki%20images/Xkxt3.png?raw=true)

The next thing to do is to iterate within the circle surface in order to update the alpha of the surface below, after that, we should have the character displayed inside of the circle, being the background the current map loaded, changing the variable of `KeepFogRemoved` to true will keep the area that the player has visited displayed:

![](https://github.com/rogerta97/FogOfWar/blob/master/Wiki%20images/FhbYT.png?raw=true)

Some validations could be done for making sure we do not write out of our circle buffer. Once we are here, the only thing lasting is to have the 3 different FOW states (clear, dim and black) implemented. To do this, we have to keep the SDL_Rect of where I have been in the FOW, if the alpha is lower than a certain value we should keep that value. 

For implementing a gradient to the circle we could modify the texture of the 32x32 bit circle and this would be in off, another way to make it is to change the opacity of each pixel depending on the position. This should be the result   

![](https://github.com/rogerta97/FogOfWar/blob/master/Wiki%20images/jkxS5.png?raw=true)

### Advantages 

* Smooth edges are done, there are actually no edges! 
* Coding it is simpler than the Tile-Based method. 

### Drawbacks

* If we want to apply FOW to bigger objects we should change the texture, that mean having a texture for every size of an entity inside the FOW. 

