## Tile-Based FOW

In some cases, games are made using tilesets, that means that the thing drawn will be made up of small squares, each one will have an ID corresponding to the tileset used. 

For implementing that FOW we just have to keep track of what is happening in every tile at every moment of the game, it's normally made with a 2D container of the same dimensions of the map that will be filled with 0, 1 or 2 depending on if it's clear, dim, or black. 

The only thing to do is to know where players are, what is the radius of the FOW and paint that zone. Then, at the time of drawing each tile, we just have to look on what is the number in the FOW container, then do whatever is needed for the game (hide enemies, draw different tiles...).

It may sound easy until this point but have in mind that this way does not remove jagged edges (not softened ones), so the algorithm will grow on complexity if we want the tiles to be softer. There are a lot of ways of programming that, once better than others, for example: 

 1. We could draw different pixel colors depending on where is the player and where the black area starts. 
 2. We could also change the color depending on the tile's position.
 3. We could generate a tileset with all borders and corners softened and then apply them when they are needed.  

### Advantages 

### Drawbacks   

## Using PNG