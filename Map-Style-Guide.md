_Consistency in map design is crucial to preserving an efficient workflow. There will be a lot of maps, so it is important that they are designed from the ground-up to be consistent._  

**Naming:** All maps are in .tscn format, with `snake_case`. A map's name consists of two elements: its `mapset` and `XY coordinates` in the world map.  The `caves` mapset at world coordinates `3,1` would be called `caves_3_1.tscn`
* `"caves"` will be the name for the standard mapset. Other mapsets could be created for testing purposes (to make alternate worlds which don't interfere with the master world).
* The world map grid works on the same top-left X Y orientation that Godot uses for its axial grid. World map `0,0` would be the upper-left corner of the world; with X increasing to the left, and Y increasing to the bottom.  


**Map Scene Tree**  
![](http://i.imgur.com/1L7kwMn.png)  
Nodes for doors, mobs, etc only need to exist in the tree if that map contains any of those elements. They can be left out, but if not they should be named by the standard.  


**Map Layout**  
![](http://i.imgur.com/ZERuP3Y.png)  
Every map must be exactly this size. Any doorways must align with doorways in their adjacent maps. Doorways which contain actual doors must be exactly 2 tiles wide.   