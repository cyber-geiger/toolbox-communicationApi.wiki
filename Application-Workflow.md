This page describes some of the most basic workflows the application should be able to handle.

### Sending a message
Plugins communicate with the toolbox-core through sockets.

[[images/sendMessage.png]]

### Register External Plugin
Registering an external plugin should happen automatically on the startup of said application after the user confirmed the usage of this plugin.

[[images/registerExternalPlugin.png]]

### Activation External Plugin
Activating an external plugin is very similar to registering an external plugin, as it happens automatically the first time an application is registered. This happens by sending an ACTIVATE_PLUGIN message to the toolbox-core containing the port on which this plugin is currently reachable.
The toolbox-core will answer with a COMAPI_SUCCESS or COMAPI_ERROR message depending on whether the activation was successful.

### Storage Requests
Storage requests from an external plugin go through a special storage controller, the passthrough controller, as external plugins do not have their own Geiger storage. The specific requests then need to be serialized and send to the toolbox-core for processing. After processing is complete, the toolbox-core sends a confirmation message (STORAGE_SUCCESS or STORAGE_ERROR).

[[images/storageEvents.png]]

### Register PluginListener
There are different ways a pluginListener can be registered. Most listeners should be registered on the localApi of the plugin itself via the localApi.registerListener() Method.
=> This isn't solved properly currently as there are two registerListener() methods one with a boolean for internal registration and one without for registering a pluginListener on the toolbox-core localApi.

### Internal Plugins
Internal plugins are directly integrated into the toolbox-core and therefore are using the same local API as the core itself (the Master local API). This allows for the simplification of certain processes as no serialization is needed.

[[images/internalCommunication.png]]

### Missing Features
- Prompt user for new Plugins and exchange secrets between plugins and core
- Communication between plugins is not fully functional due to concurrency issues (passtrough controller)
- Serialization of PluginListener/StorageListener (for external plugins)
- starting of plugins from toolbox-core
- Marking of recommendation for removal or enforcing configuration items in plugins to do so
- encrypting the database
- Using the integrated traffic light protocol to limit the visibility of data 
- Test Coverage could be greatly enhanced by integration testing (for every workflow) and adding negative tests to Unit tests
- Integration of other tools/plugins within the core
- Documentation
