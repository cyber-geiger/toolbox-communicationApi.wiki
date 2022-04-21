This document describes how to integrate the GeigerAPI into your application allowing it to register itself as a Geiger plugin.

## General

To register your plugin the GeigerApi needs to start the master plugin. For this, set the `GeigerApi.masterExecutor` value:

```dart
// Configures how the master plugin can be started.
// Syntax: [android package name];[android component name];[windows exe path]
GeigerApi.masterExecutor = 'com.example.master_app;'
    'com.example.master_app.MainActivity;'
    'C:/path/to/exe';
```

Then you will be able to call `getGeigerApi` which registers your plugin and marks it as active:

```dart
// Configures how the plugin can be started.
// Same syntax as [GeigerApi.masterExecutor].
String executor = 'com.example.app;'
    'com.example.app.MainActivity;'
    'C:/path/to/exe';
// Unique identifier of the plugin.
String pluginId = 'example-plugin';
// Privacy declaration of the plugin.
Declaration declaration = Declaration.doNotShareData;

GeigerApi api = await getGeigerApi(executor, pluginId, declaration);
```

To create the master plugin, you have to set `pluginId` to `GeigerApi.masterId`.

Now you will be able to access the storage, send messages, etc.:

```dart
// Access storage
StorageController storage = api.storage;
Node rootNode = storage.get(':');

// Send message
Message message = Message(GeigerApi.masterId, pluginId, MessageType.ping, null);
await api.sendMessage(message);

// Get all registered menu items
List<MenuItem> items = await api.getMenuList();
```

Depending on what platform you are on there is some additional configuration required.
See the platform-specific section for this.

## Android

On android the following things have to be added to the Android manifest:

```xml
<manifest>
    <application>
        <!-- Allows the plugin to be started in the background. -->
        <service
                android:name="eu.cybergeiger.communication.GeigerService"
                android:exported="true"/>
    </application>

    <queries>
        <!-- Allows the plugin to start the master plugin. -->
        <!-- "android:name" must be set the the master package name. -->
        <package android:name="com.example.master_app"/>
    </queries>
</manifest>
```

The master plugin needs to declare the following permission instead of the package query:

```xml
<uses-permission
        android:name="android.permission.QUERY_ALL_PACKAGES"
        tools:ignore="QueryAllPackagesPermission" />
```

To allow transitioning between background and foreground mode your main `FlutterActivity` needs to override the following methods:

```kotlin
import android.content.Context
import eu.cybergeiger.communication.GeigerService
import io.flutter.embedding.engine.FlutterEngine

class MainActivity: FlutterActivity() {
    // ...

    override fun provideFlutterEngine(context: Context): FlutterEngine {
        return GeigerService.claimEngine(context)
    }

    override fun cleanUpFlutterEngine(flutterEngine: FlutterEngine) {
        GeigerService.releaseEngine()
    }
}
```

## Windows

On windows, no special configuration is required. The plugin is directly executed currently even if it should start in the background.
