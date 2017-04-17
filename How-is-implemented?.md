## Tile-Based FOW

In some cases, games are made using tilesets, that means that the thing drawn will be made up of small squares, each one will have an ID corresponding to the tileset used. 

For implementing that FOW we just have to keep track of what is happening in every tile at every moment of the game, it's normally made with a 2D container of the same dimensions of the map that will be filled with 0, 1 or 2 depending on if it's clear, dim, or black. 

The only thing to do is to know where players are, what the radius of the FOW is and paint that zone. Then, at the time of drawing each tile, we just have to look on what is the number in the FOW container, then do whatever is needed for the game (hide enemies, draw different tiles...).

It may sound easy until this point but have in mind that this way does not remove jagged edges (not softened ones), so the algorithm will grow on complexity if we want the tiles to be softer. There are a lot of ways of programming that, once better than others, for example: 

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

This method consists of using a png with a circle on it, the area of that circle will be the FOW, let's see the process more detailed: 

At the first moment, we have the map drawn like normally, the first thing to do is to draw a big surface that covers all the map. 

_This documentation explains theoretically how this method is implemented since this is just an alternative and it's not the one beeing used in the solution archive. Visit [this link](http://stackoverflow.com/questions/13654753/sdl-drawing-negative-circles-fog-of-war) to get a more detailed explanation on that method and some code examples._    

### Advantages 

* Smooth edges are done, there are actually no edges! 

### Drawbacks

* The jagged edges are not solved.
* Keep track of what is the frontier for every player at every moment. 
* ITERATIONS!  

