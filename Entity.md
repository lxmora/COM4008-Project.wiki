# Entity

Base Class for all game Entities

Class Entity(drawbox : pygame.Rect, collisionbox : pygame.Rect)

### Attributes

* Rect drawbox - Stores drawn Rects for rendering purposes

* Rect collisionbox - Defines a Rect to use for the entities collision

* Surface image - Stores the sprite of the entity 

### Subclasses

* [Obstacle](https://github.com/lxmora/COM4008-Project/wiki/Wall)
* [Balloon](https://github.com/lxmora/COM4008-Project/wiki/Balloon)


