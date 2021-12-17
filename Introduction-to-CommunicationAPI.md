## CommunicationAPI Basic

CommunicationAPI handles interaction within a Geiger Network and between that Network and the Storage and UI Applications.
On Initialization the CommunicationAPI will create a MasterPlugin locally and use that as a base of operations for further registering and communication of Plugins.
The MasterPlugin can initialize any additional plugins within a network, the newly registered Plugins match the data regarding ports and executable to the ones the MasterPlugin data the other devices have registered. With this connection established the devices are now able to communicate with eachother over their designated ports. 

### Serialization

Data sent within Plugins is serialized via a List of Bytes so to keep communication compact. All the Objects within the Project use the Serializable interface and possess the toByteArrayStream(ByteSink) method to Serialize an Object and .fromByteArrayStream(ByteStream) to deserialize the Object

Example:
```MenuItem p = MenuItem('test', GeigerUrl(null, GeigerApi.masterId, 'path'), false);
ByteSink bout = ByteSink();
p.toByteArrayStream(bout);
bout.close();
ByteStream bin = ByteStream(null, await bout.bytes);
MenuItem p2 = await MenuItem.fromByteArrayStream(bin);
```


### GeigerURL

The GeigerURL provides the URL which a Plugin is available on within the Geiger network. A GeigerURL possesses:
•	the protocol. If the protocol is set to null it will default to ‘geiger’.  

•	the respective pluginId 

•	Plugin path


Constructor:
`GeigerUrl(String? protocol, String pluginId, String path)`

Example:
`final GeigerUrl url = GeigerUrl(null, 'plugin', 'some/path/to/something');`


### Menuitem

Object that represents Menuitems and its Information for the UI retrieved from the API. A Menuitem possesses:

•	a declared GeigerURL so the UI will redirect the User to the correct Plugin

•	a declaration in which Menu the Menuitem is allocated 

•	a Boolean declaring if it is enabled within the Application or not.


Constructor:
`MenuItem(this._menu, this._action, [this.enabled = true]) `

Example:
`MenuItem menu = MenuItem('testMenu', GeigerUrl(null, 'geigerAPI.master', 'geiger://plugin/path'))`


### Plugininformation

Holds information about a Plugin such as:

•	Executable

•	Port

•	CommunicationSecret


Constructor:
`PluginInformation(this.executable, this.port, [CommunicationSecret? secret])`

Example:
`PluginInformation info = PluginInformation('thisApplication.jar', 1025);`


Message
The Message Object is used to communicate between Plugins, they uniquely possess a type which indicates which action the plugin which receives the message should perform. Type of Messages:

•	Register Menu

o	Receiving Plugin saves MenuItem 

•	Deregister Menu

o	Receiving Plugin removes MenuItem

•	Register Plugin

o	Receiving Plugin saves the sent Data from global Pluginlist

•	Deregister Plugin

o	Receiving Plugin removes the sent Data from global Pluginlist

•	Activate Plugin

o	Receiving Plugin saves the sender as Plugin and sends back a success message

•	Deactivate Plugin

o	Receiving Plugin removes the sender Plugin and sends back a success message

•	Register Listener

o	Receiving Plugin adds a Listener

•	Deregister Listener

o	Receiving Plugin removes referenced Listener

•	Scan Pressed

o	???

•	Ping

o	Keep Alive Message, returns Pong

Constructor:

`Message(this.sourceId, this.targetId, this.type, this.action,[List<int>? payload, String? requestId])`

Example:

`Message msg = Message('sourceId', 'targetId', MessageType.allEvents, null);`


### Communication Secret

Communication Secrets are used to encrypt and decrypt messages sent and received within the Network. Mainly used for Prevention of a Message interjection via an Attacker. The Communication Secret can be generated and is declared within the Plugininformation of a Plugin. 

Constructor:

`CommunicationSecret(List<int>? secret)`

Example:

```
final List<int> sec = SerializerHelper.intToByteArray(Random.secure().nextInt(pow(2, 32).toInt()));
final CommunicationSecret secret3 = CommunicationSecret(sec);
```


### GeigerAPI

The Interface handling the methods used to perform various tasks in regards of what type of message is received.


