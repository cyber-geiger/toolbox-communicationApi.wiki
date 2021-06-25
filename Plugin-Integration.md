This is a short description of how to use the CommunicationAPI to integrate your plugin with the GEIGER-communicationAPI
This page is a work in progress, feel free to contribute.

**NOTE: This is the ideal scenario, communication with external plugins is poorly tested and highly experimental.**

## Integration of GEIGER-CORE (internal) Plugins:
The plugin needs a start and stop routine which will be specified in the [GEIGER-CORE repository](https://github.com/cyber-geiger/toolbox-core), that allows the plugin to be started and stopped in a non-blocking way.
Internally your plugin needs to get a LocalApi from the LocalAPiFactory: `LocalAPi localAPI = LocalApiFactory.getLocalApi(LocalAPi.MASTER)`

Starting from there the plugin is able to communicate with the core through calls to the respective methods.

For direct access to the Storage, the plugin can get a storagecontroller from the localApi: `StorageController storageController = localAPI.getStorage()`

For more information about the Storage refer to the [localStorage](https://github.com/cyber-geiger/toolbox-storage)

## Integration of external Plugins:
An external plugin needs to get the communicationAPI as a Maven dependency either from [MavenCentral](https://search.maven.org/search?q=g:eu.cyber-geiger) or the latest development Snapshots from [Sonatype](https://oss.sonatype.org/#nexus-search;quick~eu.cyber-geiger).

Furthermore, the startup routine of the plugin needs to get a LocalApi from the Factory: `LocalApi localApi = LocalApiFactory.getLocalApi("executor", "id", Declaration)`

executor: refers to a String needed to start the application (on Windows this should be the string to the executable and on Android, this should be the name used to startup the application in an Intent).
id: refers to the unique identifier of the plugin.
declaration: this is an ENUM that defines whether data sharing is allowed.

Once the LocalApi is created from the factory it should have automatically registered and activated itself with the GEIGER-Core and should therefore be able to be used.

## Using the LocalAPI:
The LocalApi provides multiple Methods to communicate with the GEIGER-Core, please refer to the Class itself for all Methods.

Example:
```
String menuName = "calculate Score"
GeigerUrl URL = new GeigerUrl(id, path); // id refers to the plugin-id, path defines a path on which the plugin listenes for this menu
localApi.registerMenu(menuName, URL);  // this will send a Message to the core to register this menu
// as a result of this call the GeigerCommunicator integrated into the LocalApi will receive a Message that contains either a 
// COMAPI_SUCCESS or COMAPI_ERROR Messagetype as a way to conclude this action. The external plugin does not need to do anything with that if it doesn't want to.
```

## Code Snippets

Some examples on how to integrate toolbox-communicationApi in your project.

Full builds will be released in [MavenCentral](https://search.maven.org/artifact/eu.cyber-geiger/toolbox-communicationApi)
Snapshots that are newer but might not be as stable can be found on [Sonatype](https://oss.sonatype.org/#nexus-search;quick~eu.cyber-geiger)

**Maven**


Add repositories
```
<repositories>
    <repository>
        <id>cyber-geiger-repo</id>
        <name>cyber-geiger-snapshots</name>
        <url>https://oss.sonatype.org/content/repositories/snapshots/</url>
    </repository>
</repositories>
```

add dependency
```
<dependencies>
  <dependency>
    <groupId>eu.cyber-geiger</groupId>
    <artifactId>toolbox-communicationApi</artifactId>
    <version>0.0.2-SNAPSHOT</version>
  </dependency>
</dependencies>
```

**Gradle**


Add repositories
```
repositories {
    maven {
        url = uri('http://repo.maven.apache.org/maven2')
        mavenContent {
            releasesOnly()
        }
    }

    maven {
        url = uri('https://oss.sonatype.org/content/repositories/snapshots/')
        mavenContent {
            snapshotsOnly()
        }
    }
}
```

Add dependency
```
implementation('eu.cyber-geiger:toolbox-communicationApi:0.0.2-SNAPSHOT')
```

