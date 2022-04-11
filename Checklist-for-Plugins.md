## General Requirements

- The plugin includes the most recent Version of the GeigerAPI.
- The plugin includes the most recent version of the GEIGER localstoarge.
- The plugin issues a `deactivatePlugin` upon shutdown`.
- The plugin issues a `registerPlugin` upon installation`.
- The plugin issues a `deregisterPlugin` upon deinastallation of a plugin.
- The plugin issues a `activatePlugin` upon startup.
- The plugin cleans out all its information from the local storage upon deinstallation.
- The plugin follows the structure specified in the [localstorage Wiki](https://github.com/cyber-geiger/toolbox-storage/wiki/Data-structures).
- The plugin does not create race condition or exzessive replication traffic if installed on multiple devices owned by the same user.
- The plugin listens to messages of type `returningControl`
- The plugin reacts to messages of type `scanButtonPressed` (optional)
- The plugin issues a message of type `scanCompleted` as a reaction on a `scanButtonPressed` as soon as completed (optional)


## Platform Specific Requirements

### Android

- The plugin listens to the intent XXX (and is available in Background for a minute).
- The plugin listens to the intent YYY and takes over the visual stack if called.

### Windows
- The plugin reacts to call to the specified executable by backgrounding a service.
- The plugin reacts to a call to the specified executable by displaying the foreground app.

