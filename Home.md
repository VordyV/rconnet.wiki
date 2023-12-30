Welcome. The Rconnet project is a python module. It was developed on version 3.11, and has not yet been tested on other versions.
The answer to the question "Why do we need this module at all, there is nothing to do?" It will be like this: Rconnet is a simple RCON client for Battlefield 2142, as well as Battlefield 2. At the time of the first version of the module, only the first game is supported, but it may work with the second, the only significant difference is in their settings. The module is made approximately according to the ORM type, for a more successful writing of the program.

At the time of the first version, only the default version of the admin script is supported.

### A simple example
```python
from rconnet.rconbf2142.default import Default

with Default("127.0.0.1", "super123") as rcon:
    name = rcon.settings.server_name()
    print(name)
    # Battlefield 2142
```
