This page describes some of the most basic workflows the application should be able to handle.

### Register External Plugin
Registering an external plugin should happen automatically on the startup of said application after the user confirmed the usage of this plugin.

--- add diagram external plugin registration

### Activation External Plugin
Activating an external plugin is very similar to registering an external plugin, as it happens automatically the first time an application is registered. This happens by sending an ACTIVATE_PLUGIN message to the toolbox-core containing the port on which this plugin is currently reachable.
The toolbox-core will answer with a COMAPI_SUCCESS or COMAPI_ERROR message depending on whether the activation was successful.

### Storage Requests
Storage requests from an external plugin go through a special storage controller, the passthrough controller, as external plugins do not have their own Geiger storage. The specific requests then need to be serialized and send to the toolbox-core for processing. After processing is complete, the toolbox-core sends a confirmation message (STORAGE_SUCCESS or STORAGE_ERROR).

--- add diagram storage requests