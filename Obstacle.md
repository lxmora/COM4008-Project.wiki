# Obstacle

Inherits from [Entity](https://github.com/lxmora/COM4008-Project/wiki/Entity)

Class Obstacle (drawbox : pygame.Rect, collisionbox : pygame.Rect)

### Attributes

* int size - Determines size of the obstacles 

* Surface image - Loads the sprit of the obstacles 

* Rect dbox - Defines drawing the position of the sprit 

* Rect cbox - Defines collisionbox 


### Function

randomPosition(self)
Randomly determines the x-position of the obstacles 


updatePosition(self, speed)
Updates the y-position of the obstacles based on the speed


