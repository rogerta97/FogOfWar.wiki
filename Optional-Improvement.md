## Jaggie Edges 

A jagged edge is an edge that is not soft and rounded, the edge of a pixel or the edge of a tile. Unless the game is not done intentionally with jagged edges it uses to be ugly at the view of the player.

Jagged edges are a common problem in the Tile-Based method since the map is built from squares, I will propose 3 extra tasks in order to implement the algorithm that I thought of. 

### TODO 6 ---- (Optional) Remove Side Edges 

Right now we have the Fog Of War fully implemented, we have the struct `player_unit` that contains the frontier but we just used it at the beginning for filling the inner points of that frontier. If we want to implement this algorithm we should take care about the frontier too when te player is moving, this is because we will check each tile on the frontier and its surroundings. 

The way to do it is iterating through the frontier of the player and checking what are its neighbor tiles, but make it orderly. First, we will check for left and right since they will never overlap. The way of making checkings will be accessing to the Fog Of War data container through `Get()` function:  

  if (Get((*it).x - 1, (*it).y) == dim_middle) && Get((*it).x, (*it).y) == dim_clear)); // It means it is on the left

Once we made that checking for left and right we should obtain this: 

![](https://github.com/rogerta97/FogOfWar/blob/master/Wiki%20images/Soft_Sides.jpg?raw=true)

After that, we should do the same iteration but now we will check for the verticals, here collisions start to appear: 

![](https://github.com/rogerta97/FogOfWar/blob/master/Wiki%20images/Soft_vertical.jpg?raw=true) 

For solving it, we should draw the corresponding corners depending on the way they intercept, in the previous case, for example, a left tile + an up tile, it forms an inner corner on the upper-left side. 

NOTE: We should not iterate again, we should check what is in the tile before setting another id!

This should be the result:  



