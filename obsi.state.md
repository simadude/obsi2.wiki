> [!WARNING]
This module has been deprecated and removed since v2.2.0\
This documentation page only exists for those who are still on the older version.\
Please update.

This is a module for Obsi that is used to manage the state of the game and its scenes.

Functions of obsi.state:
|function|description|
|--------------|------------|
|[obsi.state.newScene](#obsistatenewScene)|Creates a new obsi.Scene object.|
|[obsi.state.getScene](#obsistategetScene)|Returns an existing obsi.Scene object by its name, will return nil if the scene with this name doesn't exist.|
|[obsi.state.setScene](#obsistatesetScene)|Sets the field of the private scenes table to a passed scene. Will remove a scene from that field if the passed scene is nil.|
|[obsi.state.everyScene](#obsistateeveryScene)|Basically just `pairs()` iterator.|
|[obsi.state.setGlobal](#obsistatesetGlobal)|Sets a variable to some value. Doesn't pollute the global environment.|
|[obsi.state.getGlobal](#obsistategetGlobal)|Gets a variable under specific name.|

## Functions
### obsi.state.newScene
Creates a new obsi.Scene object.

Declared as:
```lua
state.newScene(sceneName: string) -> obsi.Scene
```

### obsi.state.getScene
Returns an existing obsi.Scene object by its name, will return nil if the scene with this name doesn't exist.

Declared as:
```lua
state.getScene(sceneName: string) -> obsi.Scene?
```

### obsi.state.setScene
Sets the field of the private scenes table to a passed scene. Will remove a scene from that field if the passed scene is nil.

Declared as:
```lua
state.setScene(sceneName: string, scene: obsi.Scene?)
```

### obsi.state.everyScene
Basically just `pairs()` iterator.

Declared as:
```lua
state.everyScene() -> function
```

### obsi.state.setGlobal
Sets a variable to some value. Doesn't pollute the global environment.

Declared as:
```lua
state.setGlobal(name: string, val: any)
```

### obsi.state.getGlobal
Gets a variable under specific name.

Declared as:
```lua
state.getGlobal(name: string) -> any
```