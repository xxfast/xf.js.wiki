

#### new Scene() 

- Represents a single scene that contains child sprite elements






##### Returns


- `Void`



#### Scene.constructor(id[, x&#x3D;0, y&#x3D;0, w&#x3D;0, h&#x3D;0, h&#x3D;0]) 

Create an Scene.




##### Parameters

| Name | Type | Description |  |
| ---- | ---- | ----------- | -------- |
| id | `string`  | - name of the Scene. | &nbsp; |
| x&#x3D;0 | `number`  | - x position. | *Optional* |
| y&#x3D;0 | `number`  | - y position. | *Optional* |
| w&#x3D;0 | `int`  | - desired width. | *Optional* |
| h&#x3D;0 | `int`  | - desired height. | *Optional* |
| h&#x3D;0 | `int`  | - desired height. | *Optional* |




##### Returns


- `Void`



#### Scene.contains(obj) 

checks whether the givens gameobject is a part of this scene




##### Parameters

| Name | Type | Description |  |
| ---- | ---- | ----------- | -------- |
| obj | `GameObject`  | - the object to check | &nbsp; |




##### Returns


- `int`  index found



#### Scene.add(args) 

adds gameobjects to the scene




##### Parameters

| Name | Type | Description |  |
| ---- | ---- | ----------- | -------- |
| args | `Array.<GameObject>`  | - the gameobjects to add to the scene. | &nbsp; |




##### Returns


- `Scene`  itself



#### Scene.remove(obj) 

removes a gameobject from the scene




##### Parameters

| Name | Type | Description |  |
| ---- | ---- | ----------- | -------- |
| obj | `GameObject`  | - the canvas to draw the scene on. | &nbsp; |




##### Returns


- `Void`



#### Scene.observe(camera) 

adds and sets the observer for the scene




##### Parameters

| Name | Type | Description |  |
| ---- | ---- | ----------- | -------- |
| camera | `Camera`  | - the camera to set to observe through | &nbsp; |




##### Returns


- `Scene`  itself



#### Scene.initialise() 

initialise the scene and components






##### Returns


- `Void`



#### Scene.update() 

updates the scene once






##### Returns


- `Void`



#### Scene.clear(c) 

clear the rendered patch for the scene




##### Parameters

| Name | Type | Description |  |
| ---- | ---- | ----------- | -------- |
| c | `context`  | - the canvas to clear the canvas scene on. | &nbsp; |




##### Returns


- `Void`



#### Scene.render(c[, camera&#x3D;false]) 

renders the scene on the given canvas,
if a camera is proviced, then as seen from the given camera




##### Parameters

| Name | Type | Description |  |
| ---- | ---- | ----------- | -------- |
| c | `context`  | - the canvas to draw the scene on. | &nbsp; |
| camera&#x3D;false | `Camera`  | - the camera to look at the scene from. | *Optional* |




##### Returns


- `Void`