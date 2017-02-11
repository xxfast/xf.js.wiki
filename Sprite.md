
## Class: Sprite
Represents a singular sprite with embedded physics.

### Sprite.resource(url) 

Represents a singular sprite with embedded physics.

**Parameters**

**url**: `Array.&lt;string&gt;`, location of the images layer by layer.


### Sprite.translate(x, y) 

moves the  sprite to the given position

**Parameters**

**x**: `int`, x position to move.

**y**: `int`, y position to move.


### Sprite.transform(width, height) 

transform the  sprite to the given scale

**Parameters**

**width**: `int`, desired width.

**height**: `int`, desired height.


### Sprite.rotate(degree) 

rotates the  sprite by given amount of degrees

**Parameters**

**degree**: `int`, amount of degrees to move.


### Sprite.center(x, x) 

sets the origin of the sprite to the given position

**Parameters**

**x**: `int`, anchor in the x position.

**x**: `int`, anchor in the y position.


### Sprite.velocity(x, y-) 

sets the velocity of the sprite

**Parameters**

**x**: `int`, horizontal velocity component.

**y-**: `int`, vertical velocity component.


### Sprite.accelerate(x, y-) 

increases the acceleration of the sprite

**Parameters**

**x**: `int`, horizontal acceleration component.

**y-**: `int`, vertical acceleration component.


### Sprite.force(x, y-) 

applies a force to the sprite

**Parameters**

**x**: `int`, horizontal force component.

**y-**: `int`, vertical force component.


### Sprite.weight(x) 

sets the weight of the sprite

**Parameters**

**x**: `int`, weight to set.


### Sprite.collideon(mask) 

Represents a singular sprite with embedded physics.

**Parameters**

**mask**: `string`, url of the mask to set.


### Sprite.getCollisionMask() 

get the collision mask of the sprite


### Sprite.colliding(sprite) 

Represents a singular sprite with embedded physics.

**Parameters**

**sprite**: `string`, Sprite object this object colliding with.


### Sprite.update() 

updates the sprite once


### Sprite.render(c) 

renders the sprite on the given canvas

**Parameters**

**c**: `int`, the canvas to draw the sprite on.




* * *










