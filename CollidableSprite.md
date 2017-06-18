

#### new CollidableSprite() 

- Represents a component that defines a collidable behaviors like collideon, bounds etc.






##### Returns


- `Void`



#### CollidableSprite.weight(x) 

sets the weight of the sprite




##### Parameters

| Name | Type | Description |  |
| ---- | ---- | ----------- | -------- |
| x | `int`  | - weight to set. | &nbsp; |




##### Returns


- `Sprite`  itself



#### CollidableSprite.bounds() 

calculate the bounds object of the this sprite






##### Returns


- `Object`  bounds - bounds object formated as {top:,right:,down:,left:}.



#### CollidableSprite.within(obj) 

Sees if one game object is within another sprite




##### Parameters

| Name | Type | Description |  |
| ---- | ---- | ----------- | -------- |
| obj | `GameObject`  | - GameObject to see if this is within. | &nbsp; |




##### Returns


- `Void`



#### CollidableSprite.collideon(mask, state) 

sets the custom collision mask for the current, or provided state of the sprite




##### Parameters

| Name | Type | Description |  |
| ---- | ---- | ----------- | -------- |
| mask | `String`  | - url of the mask to set. | &nbsp; |
| state | `State`  | - the state of which the collider applies to. | &nbsp; |




##### Returns


- `Sprite`  itself



#### CollidableSprite.mask() 

get the collision mask of the sprite






##### Returns


- `Sprite`  itself



#### CollidableSprite.colliding(sprite) 






##### Parameters

| Name | Type | Description |  |
| ---- | ---- | ----------- | -------- |
| sprite | `string`  | - Sprite object this object colliding with. | &nbsp; |




##### Returns


- `bool`  colliding

