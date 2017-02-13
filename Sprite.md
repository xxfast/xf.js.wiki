
# Class: Sprite


* * *

## Class: Sprite
- Represents a singular sprite with embedded physics.



### Sprite.state() 

returns the current state the sprite is in

**Returns**: `state`, current state

### Sprite.goto(id) 

set the current state of the animation

**Parameters**

**id**: `string`, unique name of the animation to go to


### Sprite.play(fpt) 

plays the animation associated in the state (if any)

**Parameters**

**fpt**: `string`, sets the speed of playback [<0=slowmotion, 0=stopped, 1=normal, 1>=fastmotion]


### Sprite.stop() 

stops the animation associated in the state (if any)


### Sprite.rewind(to) 

rewinds the animation associated in the state (if any)
rewinds to the start by default.

**Parameters**

**to**: `in`, sets the frame to rewind to


### Sprite.source(url) 

sets a static layered image resources for the desired sprite
important ! - the last last layer renders on top
important ! - the first layer will be used as the collision mask by defult

**Parameters**

**url**: `Array.&lt;string&gt;`, location of the images layer by layer.


### Sprite.animate(name, urls, nr, nc, sf, repeat) 

sets animated spritesheet resources for the desired sprite
important ! - the last last layer renders on top
important ! - the first layer will be used as the collision mask by defult

**Parameters**

**name**: `string`, unique name to identify each animation state

**urls**: `Array.&lt;string&gt;`, location(s) of the spritesheet images layer by layer.

**nr**: `int`, number of rows in the spritesheet

**nc**: `int`, number of colomns in the spritesheet

**sf**: `string`, starting frame of the said state

**repeat**: `int`, times should the animation repeat [-1: repeat forever, 0:don't animate , 1:repeat once ...]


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


### Sprite.center(x, y) 

sets the origin of the sprite to the given position
if called without parameters, it defaults to center of the sprite

**Parameters**

**x**: `int`, anchor in the x position.

**y**: `int`, anchor in the y position.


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

**Parameters**

**mask**: `string`, url of the mask to set.


### Sprite.getCollisionMask() 

get the collision mask of the sprite


### Sprite.colliding(sprite) 

**Parameters**

**sprite**: `string`, Sprite object this object colliding with.


### Sprite.update() 

updates the sprite once




* * *









