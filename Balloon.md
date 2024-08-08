# Balloon

Inherits from [Entity](https://github.com/lxmora/COM4008-Project/wiki/Entity)

Class Balloon(drawbox : pygame.Rect, collisionbox : pygame.Rect)

### Attributes

* int velocity - velocity of the balloon in px/s, positive is right

### Functions

moveLeft(self) - 
changes the velocity of the balloon to the left

moveRight(self) - 
changes the velocity of the ballon to the right 

updatePosition(self) -
updates the position based on the velocity 
