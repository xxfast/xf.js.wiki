

#### new Camera() 

- Represents a camera that captures a scene.






##### Returns


- `Void`



#### Camera.constructor([id], target[, x&#x3D;0, y&#x3D;0, w&#x3D;0, h&#x3D;0]) 

Create an Camera.




##### Parameters

| Name | Type | Description |  |
| ---- | ---- | ----------- | -------- |
| id | `string`  | - name of the Camera. | *Optional* |
| target | `Scene`  | - the scene the camera targted at. | &nbsp; |
| x&#x3D;0 | `number`  | - x position. | *Optional* |
| y&#x3D;0 | `number`  | - y position. | *Optional* |
| w&#x3D;0 | `int`  | - desired width. | *Optional* |
| h&#x3D;0 | `int`  | - desired height. | *Optional* |




##### Returns


- `Void`



#### Camera.targets(target) 

targets the camera at the given scene




##### Parameters

| Name | Type | Description |  |
| ---- | ---- | ----------- | -------- |
| target | `Scene`  | - the scene the camera targted at. | &nbsp; |




##### Returns


- `Camera`  itself



#### Camera.tracks(object) 

camera tracks the given object




##### Parameters

| Name | Type | Description |  |
| ---- | ---- | ----------- | -------- |
| object | `GameObject`  | - the object the camera starts tracking. | &nbsp; |




##### Returns


- `Camera`  itself



#### Camera.zoom(amount, keepRatio) 

camera zooms in to, and keeps the constain ratio if enabled




##### Parameters

| Name | Type | Description |  |
| ---- | ---- | ----------- | -------- |
| amount | `int`  | - amount to zoom in on. | &nbsp; |
| keepRatio | `bool`  | - should the camera keep constent ratio while zooming. | &nbsp; |




##### Returns


- `Camera`  itself



#### Camera.capture(c) 

renders the containts within tha camera to the given canvas




##### Parameters

| Name | Type | Description |  |
| ---- | ---- | ----------- | -------- |
| c | `context`  | - the canvas to draw the camera on. | &nbsp; |




##### Returns


- `Void`



#### Camera.absolute(relative) 

converts camera relative position to absolute position




##### Parameters

| Name | Type | Description |  |
| ---- | ---- | ----------- | -------- |
| relative | `vector2`  | - position witin the camera. | &nbsp; |




##### Returns


- `vector2`  absolute - absolute position



#### Camera.relative(relative) 

converts camera relative position to absolute position




##### Parameters

| Name | Type | Description |  |
| ---- | ---- | ----------- | -------- |
| relative | `vector2`  | - position witin the camera. | &nbsp; |




##### Returns


- `vector2`  absolute - absolute position



#### Camera.update() 

updates the camera just once






##### Returns


- `Void`



#### Camera.render(c) 

renders the camera itself




##### Parameters

| Name | Type | Description |  |
| ---- | ---- | ----------- | -------- |
| c | `context`  | - the canvas to draw the camera on. | &nbsp; |




##### Returns


- `Void`

