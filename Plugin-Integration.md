This document describes how to integrate the GeigerAPI into your application allowing it to register itself as a Geiger plugin.

## General

To register your plugin the GeigerApi needs to start the master plugin. For this, set the `GeigerApi.masterExecutor` value:

```dart
// Configures how the master plugin can be started.
// Should be a string with entries separated by ";"
// 0: <android package name>
// 1: <android component name>
// 2: <windows foreground script>
// 3: <ios link>
GeigerApi.masterExecutor = 'com.example.master_app;'
    'com.example.master_app.MainActivity;'
    'cd /d C:/geiger/master\nstart C:/geiger/master/master.exe;'
    'https://master.cyber-geiger.eu;'
    'cd /d C:/geiger/master\nstart C:/geiger/master/master.exe hidden';
```

Then you will be able to call `getGeigerApi` which registers your plugin and marks it as active:

```dart
// Configures how the plugin can be started.
// Same syntax as [GeigerApi.masterExecutor].
String executor = 'com.example.app;'
    'com.example.app.MainActivity;'
    'cd /d C:/geiger/client\nstart C:/geiger/master/client.exe;'
    'https://client.cyber-geiger.eu;'
    'cd /d C:/geiger/client\nstart C:/geiger/master/client.exe hidden';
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

### Executor Configuration

The two windows entries in the executor are the contents of batch scripts for the background and foreground start respectively. When an inactive plugin gets requested, the correct script will be executed using `explorer.exe <tmp script file>`. This prevents privilege inheritance and completely isolates the two plugins. It is recommended to pass custom arguments to the program like `hidden` or `background` to differentiate between a background and a foreground start.

### Universal Windows Platform Applications

There are two ways to start a UWP app. Either via a URI:

```cmd
explorer.exe ms-windows-store://
```

Or by specifying the package family name and application id:

```cmd
explorer.exe shell:appsFolder\Microsoft.WindowsStore_8wekyb3d8bbwe!App
```

### Background start

The management of the window is left to the plugin authors for maximum flexibility.
A simple way to achieve a background start is to make the window initially invisible. In Win32 apps this can be achieved by removing `WS_VISIBLE` from the `CreateWindow` call in the C++ code:

```cpp
HWND window = CreateWindow(
    window_class, title.c_str(), WS_OVERLAPPEDWINDOW, // WS_VISIBLE omitted as app should start hidden
    Scale(origin.x, scale_factor), Scale(origin.y, scale_factor),
    Scale(size.width, scale_factor), Scale(size.height, scale_factor),
    nullptr, nullptr, GetModuleHandle(nullptr), this);
```

Then the window can be made visible if desired using a library like [`window_manager`](https://pub.dev/packages/window_manager). This needs to be done for a foreground start or if the plugin receives a `MessageType.returningControl` message.
