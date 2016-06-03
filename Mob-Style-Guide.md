(Hopefully), each mob type should be unique enough that they shouldn't conform too tightly to a convention. However, some hard rules must be followed in order for a mob to function in the game, and prevent future headaches/confusion.    

* Mobs should be saved in .tscn format.
* **Collision and Raycasts regarding collision must detect collision layer bits 0 and 9**. A special collision boundary around the map screens is set to layer bit 9; a special bounding box which should only apply to Mobs (and all Mobs).
* A mob's root node should be KinematicBody2D, unless it is an immobile enemy, in which case it should be a StaticBody2D.
* Any mob which is **capable of taking damage from player weapons must have the function 'mob_take_damage' within its script**, which processes the result of taking damage.  
* A mob's script should share the same name as its scene (if your mob is goomba.tscn, its script should be goomba.gd).
  
  
A Mob scene tree structure should resemble the following:  
![](http://i.imgur.com/AvKeBzj.png)  
These are nodes which should be common to most mob types. Other nodes added should have descriptive PascalCase names.  