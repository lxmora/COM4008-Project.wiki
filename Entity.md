# Entity

Base Class for all game Entities

Class Entity(drawbox : pygame.Rect, collisionbox : pygame.Rect)

### Attributes

* Rect drawbox - Stores drawn Rects for rendering purposes

* Rect collisionbox - Defines a Rect to use for the entities collision

### Functions

* moveLeft(self) - changes the velocity of the balloon to the left

* moveRight(self) - changes the velocity of the ballon to the right 


### Subclasses

* [Wall](https://github.com/lxmora/COM4008-Project/wiki/Wall)
* [Balloon](https://github.com/lxmora/COM4008-Project/wiki/Balloon)

