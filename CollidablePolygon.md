

#### new CollidablePolygon() 

- Represents a component that defines a collidable behaviors like collideon, bounds for Polygons etc.






##### Returns


- `Void`



#### CollidablePolygon.bounds() 








##### Returns


- `Object`  bounds - bounds object formated as {top:,right:,down:,left:}.



#### CollidablePolygon.within(obj) 

Sees if one game object is within another sprite




##### Parameters

| Name | Type | Description |  |
| ---- | ---- | ----------- | -------- |
| obj | `GameObject`  | - GameObject to see if this is within. | &nbsp; |




##### Returns


- `Void`




### /Users/Isuru/Developer/xf/xf.js/src/lib/geometry/components/Renderable.js


#### new RenderablePolygon() 

- Represents a component that defines renderable behaviour of a sprite






##### Returns


- `Void`



#### RenderablePolygon.render(c, camera) 

renders the polygon on the given canvas,
and if a camera is provided, then as seen from given camera




##### Parameters

| Name | Type | Description |  |
| ---- | ---- | ----------- | -------- |
| c | `context`  | - the canvas context to draw the polygon on. | &nbsp; |
| camera | `Camera`  | - the camera to look at the polygon from. | &nbsp; |




##### Returns


- `Void`
