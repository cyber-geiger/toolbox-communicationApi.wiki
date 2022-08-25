
Zeit Blätter Mittwoch morgen meeting 10:00
Dokumentation Freitag Perfekt!!!!
Branch mergen !!

iOS start code in plugin starter verschieben


Changelong nachführen
Liste für Übergabe bis Dienstag
Zeit Blätter von Geiger Time Entry (evtl. Hermann Grieder fragen)


Übergabe:

Apple Developer Account -->
	Erstellte Apps > unter anderem Account neu erstellen


30. August:

MacBook Pro inkl. Satechi Multiport Adapter
HP Notebook inkl. Dockingstation
2 Bildschirme
Headset
Diverse Kabel, USB Hubs

Github Organisation Permissions
Geiger Cloud Permissions

22. August

09:00 - 13:00 
13:40 - 18:20 -- Total: 8.66h

23. August

09:00 - 12:10 
12:45 - 17:00 -- Total: 7.44h

24. August

09:20 - 13:05
13:45 - 18:00


## General Requirements

- The plugin includes the most recent version of the GeigerAPI.
- The plugin includes the most recent version of the GEIGER local storage.
- The plugin issues a `deactivatePlugin` upon shutdown.
- The plugin issues a `registerPlugin` upon installation.
- The plugin issues a `deregisterPlugin` upon uninstallation of a plugin.
- The plugin issues an `activatePlugin` upon startup.
- The plugin cleans out all its information from the local storage upon uninstallation.
- The plugin follows the structure specified in the [localstorage Wiki](https://github.com/cyber-geiger/toolbox-storage/wiki/Data-structures).
- The plugin does not create race conditions or excessive replication traffic if installed on multiple devices owned by the same user.
- The plugin listens to messages of type `returningControl`.
- The plugin reacts to messages of type `scanButtonPressed`. (optional)
- The plugin issues a message of type `scanCompleted` as a reaction on a `scanButtonPressed` as soon as completed. (optional)


## Platform Specific Requirements

### Android

- The plugin exports the `eu.cybergeiger.communication.GeigerService` service. (for background starting)
- The plugin listens to the intent specified in its executor string. (for foreground starting)
- The plugin uses `GeigerService.claimEngine(context)` and `GeigerService.releaseEngine()` to interact with the engine for foreground purposes.

Basic example:
```kotlin
class MainActivity : FlutterActivity() {
    override fun provideFlutterEngine(context: Context): FlutterEngine {
        return GeigerService.claimEngine(context)
    }

    override fun cleanUpFlutterEngine(flutterEngine: FlutterEngine) {
        GeigerService.releaseEngine()
    }
}
```

### Windows
- The plugin reacts to call to the specified executable by backgrounding a service.
- The plugin reacts to a call to the specified executable by displaying the foreground app.

### iOS

- The plugin has an Apple Associated Domain
- The project has the Associated Domain capability
- The plugin reacts to URL method calls sent over the flutter messaging channel
- The plugin reacts to URL method calls with redirects sent over the flutter messaging channel
- 





