### Dependency Management

This is the core of BlueAPI.

***

#### setRoot(root)
Sets the root directory for loading modular api's.  
Use cautiously. Will affect all scripts using the api.  

#### load(module, reset)
Loads the module from the current root directory.  
If reset is true, api will be forced to re-load.  

#### unload(module)
Unloads the module.  

#### loadBlue()
Loads all api's needed for BlueAPI.  
You can safely use setRoot after calling this.  

#### depend(apis)
Loads all given apis.  
apis should be an object with api names as string elements.  