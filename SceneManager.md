

#### contains(scene) 

checks whether the givens scene is a part of this game




##### Parameters

| Name | Type | Description |  |
| ---- | ---- | ----------- | -------- |
| scene | `Scene`  | - the scene to check | &nbsp; |




##### Returns


- `int`  index found



#### add(scene) 

adds a given scene to the list of scenes




##### Parameters

| Name | Type | Description |  |
| ---- | ---- | ----------- | -------- |
| scene | `Scene`  | - the scene to add | &nbsp; |




##### Returns


- `Sprite`  itself



#### set(scene) 

sets a given scene to the current of scene




##### Parameters

| Name | Type | Description |  |
| ---- | ---- | ----------- | -------- |
| scene | `Scene`  | - the scene to add | &nbsp; |




##### Returns


- `Sprite`  itself



#### get(id) 

gets the first scene that matches the id




##### Parameters

| Name | Type | Description |  |
| ---- | ---- | ----------- | -------- |
| id | `string`  | - id of the scene to get | &nbsp; |




##### Returns


- `Scene`  found[=null]



#### remove(id) 

removes the first scene that matches the id




##### Parameters

| Name | Type | Description |  |
| ---- | ---- | ----------- | -------- |
| id | `string`  | - the id of the scene to remove | &nbsp; |




##### Returns


- `Scene`  the removed scene



#### process() 

processes the current scene the SceneManager is focused on






##### Returns


- `Void`



#### render() 

render the current scene the SceneManager is focused on






##### Returns


- `Void`
