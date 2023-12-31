The Rconnet API will be described here

***

# TCPClient
_class_ rconnet.rconbf2142.tcpclient.TCPClient()

**TCPClient(** _address: str, password: int, port: int=4711, reconnect: bool=True, debug: bool=True, debug_format:str="%(levelname)s:%(message)s", debug_level:object=logging.DEBUG_ **)**

> **Parameters:**
> * **address** - Data type [_**string**_](https://docs.python.org/3/library/stdtypes.html#str). IPv4 server address
> * **password** - Data type [_**string**_](https://docs.python.org/3/library/stdtypes.html#str).
> * **port** - Data type [_**integer**_](https://docs.python.org/3/library/functions.html#int). The default port is 4711
> * **reconnect** - Data type [_**boolean**_](https://docs.python.org/3/library/functions.html#bool). At the time of the first version, it does not work. It is responsible for auto-connection when the connection is disconnected. The client will reconnect itself if the parameter is True.
> * **debug** - Data type [_**boolean**_](https://docs.python.org/3/library/functions.html#bool). Print event messages to the console, such as connection, loss of connection, sending data, receiving, etc.
> * **debug_format** - Data type [_**string**_](https://docs.python.org/3/library/logging.html#logrecord-attributes). The format can be any. To understand which format is possible, you can check the documentation of the logging module
> * **debug_level** Data type [_**logging**_](https://docs.python.org/3/library/logging.html#logging-levels). 

> **Methods:**
> * **log**
> * _property_ **status**
> * **start**
> * **pre_init**
> * **is_closed**
> * **close**
> * **rcon_invoke**

### log()
Print client events to the console. It works if the debug attribute = True 

* **Attributes:** _* - variable number of arguments_
* **Return:** _**None**_

### status
_property_ Setter and getter. Returns or sets the client status.

* **Attributes:** status: _**TCPClientStatuses**_
* **Return:** _**TCPClientStatuses**_

### start()
Creates a connection with the server.

* **Return:** [_**Bool**_](https://docs.python.org/3/library/functions.html#bool)

### pre_init()
Called by the _start_ method upon successful connection to the server.

* **Return:** _**None**_

### is_closed()
Indicates whether the connection to the server is closed.

* **Return:** [_**Bool**_](https://docs.python.org/3/library/functions.html#bool)

### close()
If the connection is active, it will close the socket.

* **Return:** _**None**_

### rcon_invoke()
One of the main methods. Responsible for interacting with the server, sends commands and returns the result.

* **Attributes:** command: [_**Str**_](https://docs.python.org/3/library/stdtypes.html#str)
* **Return:** [_**Str**_](https://docs.python.org/3/library/stdtypes.html#str) If the response came empty, it will return _None_.

***

# TCPClientStatuses
_class_ rconnet.rconbf2142.tcpclient.TCPClientStatuses()

**TCPClient()**

> **Fields:**
> * **DISABLED**
> * **CONNECTED**
> * **RECONNECTING**

***

# Default
_class_ rconnet.rconbf2142.default.Default([TCPClient](#TCPClient))
> _[TCPClient](#TCPClient) parent class_

**Default(** *args, **kwargs **)**

> **Parameters:**
> * **address** - Data type [_**string**_](https://docs.python.org/3/library/stdtypes.html#str). IPv4 server address
> * **password** - Data type [_**string**_](https://docs.python.org/3/library/stdtypes.html#str).
> * **port** - Data type [_**integer**_](https://docs.python.org/3/library/functions.html#int). The default port is 4711
> * **reconnect** - Data type [_**boolean**_](https://docs.python.org/3/library/functions.html#bool). At the time of the first version, it does not work. It is responsible for auto-connection when the connection is disconnected. The client will reconnect itself if the parameter is True.
> * **debug** - Data type [_**boolean**_](https://docs.python.org/3/library/functions.html#bool). Print event messages to the console, such as connection, loss of connection, sending data, receiving, etc.
> * **debug_format** - Data type [_**string**_](https://docs.python.org/3/library/logging.html#logrecord-attributes). The format can be any. To understand which format is possible, you can check the documentation of the logging module
> * **debug_level** Data type [_**logging**_](https://docs.python.org/3/library/logging.html#logging-levels). 

> **Methods:**
> * _property_ **users**
> * _property_ **players**
> * **run_next_level**
> * **run_level**
> * **current_level**
> * **set_next_level**
> * **restart_map**
> * **say**

### users
_property_ Getter. Returns a list of all connected clients to the RCON server.

* **Return:** [_**List**_](https://docs.python.org/3/library/stdtypes.html#list) _(type, address, port)_

### players
_property_ Getter. Returns a list of objects of all players.

* **Return:** _**Player**_

### run_next_level()
Launches the next map.

* **Return:** [_**Str**_](https://docs.python.org/3/library/stdtypes.html#str) If the response came empty, it will return _None_.

### run_level()
Direct launch of the map. It requires the name, type, and size of the map to run it. It is usually used if the map is not in the list.

* **Attributes:** name: [_**Str**_](https://docs.python.org/3/library/stdtypes.html#str), game_mode: [_**Str**_](https://docs.python.org/3/library/stdtypes.html#str), size: [_**Int**_](https://docs.python.org/3/library/functions.html#int)
* **Return:** [_**Str**_](https://docs.python.org/3/library/stdtypes.html#str) If the response came empty, it will return _None_.

### current_level()
The number of the current map in the list.

* **Return:** [_**Str**_](https://docs.python.org/3/library/stdtypes.html#str) If the response came empty, it will return _None_.

### set_next_level()
Place the next map according to its ID in the list.

* **Attributes:** id: [_**Str**_](https://docs.python.org/3/library/functions.html#int)
* **Return:** [_**Str**_](https://docs.python.org/3/library/stdtypes.html#str) If the response came empty, it will return _None_.

### restart_map()
Restarts the current round.

* **Return:** [_**Str**_](https://docs.python.org/3/library/stdtypes.html#str) If the response came empty, it will return _None_.

### say()
Sends a message to the chat that is visible to all players.

* **Attributes:** message: [_**Str**_](https://docs.python.org/3/library/functions.html#int)
* **Return:** [_**Str**_](https://docs.python.org/3/library/stdtypes.html#str) If the response came empty, it will return _None_.

### settings
Settings Manager.

* **Return:** _**Settings**_

### maplist
Maplist Manager.

* **Return:** _**Maplist**_

### banmanager
Banmanager manager

* **Return:** _**Banmanager**_

***

# Player
_class_ rconnet.rconbf2142.default.Player()

**Player(** client, id, nick, key=None, address=None, port=None, **kwargs **)**

> **Parameters:**
> * **client** - Data type [_**TCPClient**_](#TCPClient)
> * **id** - Data type [_**string**_](https://docs.python.org/3/library/stdtypes.html#str). ID in the game.
> * **nick** - Data type [_**string**_](https://docs.python.org/3/library/stdtypes.html#str).
> * **key** - Data type [_**string**_](https://docs.python.org/3/library/stdtypes.html#str).
> * **address** - Data type [_**string**_](https://docs.python.org/3/library/stdtypes.html#str).
> * **port** - Data type [_**string**_](https://docs.python.org/3/library/stdtypes.html#str).

> **Methods:**
> * **kick**
> * **ban**
> * **ban_key**

### kick()
Kicks the player from the server.

* **Return:** [_**Str**_](https://docs.python.org/3/library/stdtypes.html#str) If the response came empty, it will return _None_.

### ban()
Ban the address for a certain period. By default, the period is permanent

* **Attributes:** period="perm": [_**Str**_](https://docs.python.org/3/library/functions.html#int)
* **Return:** [_**Str**_](https://docs.python.org/3/library/stdtypes.html#str) If the response came empty, it will return _None_.

### ban_key()
Ban the key for a certain period. By default, the period is permanent

* **Attributes:** period="perm": [_**Str**_](https://docs.python.org/3/library/functions.html#int)
* **Return:** [_**Str**_](https://docs.python.org/3/library/stdtypes.html#str) If the response came empty, it will return _None_.

### id
The ID of the player in the game

* **Return:** [_**Str**_](https://docs.python.org/3/library/stdtypes.html#str)

### nick

* **Return:** [_**Str**_](https://docs.python.org/3/library/stdtypes.html#str)

### key
The unique user ID is key.

* **Return:** [_**Str**_](https://docs.python.org/3/library/stdtypes.html#str)

### address
It has the IPv4 format

* **Return:** [_**Str**_](https://docs.python.org/3/library/stdtypes.html#str)

### port

* **Return:** [_**Str**_](https://docs.python.org/3/library/stdtypes.html#str)