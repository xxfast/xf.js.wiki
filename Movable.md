
#### new Movable() 

- Represents a component that defines a behaviors like move, translate etc.






##### Returns


- `Void`



#### Movable.translate(x, y) 

translales the object to the given position




##### Parameters

| Name | Type | Description |  |
| ---- | ---- | ----------- | -------- |
| x | `int`  | - x position to move. | &nbsp; |
| y | `int`  | - y position to move. | &nbsp; |




##### Returns


-  {}



#### Movable.move(x, y) 

moves the object by the given amount




##### Parameters

| Name | Type | Description |  |
| ---- | ---- | ----------- | -------- |
| x | `int`  | - x amount to move. | &nbsp; |
| y | `int`  | - y amount to move. | &nbsp; |




##### Returns


- `Void`



#### Movable.velocity(x, y-) 

sets the velocity of the object




##### Parameters

| Name | Type | Description |  |
| ---- | ---- | ----------- | -------- |
| x | `int`  | - horizontal velocity component. | &nbsp; |
| y- | `int`  | vertical velocity component. | &nbsp; |




##### Returns


- `GameObject`  itself



#### Movable.accelerate(x, y-) 

increases the acceleration of the  object




##### Parameters

| Name | Type | Description |  |
| ---- | ---- | ----------- | -------- |
| x | `int`  | - horizontal acceleration component. | &nbsp; |
| y- | `int`  | vertical acceleration component. | &nbsp; |




##### Returns


- `GameObject`  itself



#### Movable.force(x, y-) 

applies a force to the object




##### Parameters

| Name | Type | Description |  |
| ---- | ---- | ----------- | -------- |
| x | `int`  | - horizontal force component. | &nbsp; |
| y- | `int`  | vertical force component. | &nbsp; |




##### Returns


- `GameObject`  itself



#### Movable.process() 

defines how the movable component change state on one update






##### Returns


- `Void`

