# Entity

Base Class for all game Entities

Class Entity(drawbox : pygame.Rect, collisionbox : pygame.Rect)

### Attributes

* Rect drawbox - Stores drawn Rects for rendering purposes

* Rect collisionbox - Defines a Rect to use for the entities collision

### Functions

* myFunc(moveLeft : self, moveRight : self):
  changing the velocity of the balloon

*


### Subclasses

* [Wall](https://github.com/lxmora/COM4008-Project/wiki/Wall)
* [Balloon](https://github.com/lxmora/COM4008-Project/wiki/Balloon)

