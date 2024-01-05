Welcome. The Rconnet project is a python module. It was developed on version 3.11, and has not yet been tested on other versions.
The answer to the question "Why do we need this module at all, there is nothing to do?" It will be like this: Rconnet is a simple RCON client for Battlefield 2142, as well as Battlefield 2. At the time of the first version of the module, only the first game is supported, but it may work with the second, the only significant difference is in their settings. The module is made approximately according to the ORM type, for a more successful writing of the program.

At the time of the first version, only the default version of the admin script is supported.

### A simple example
Below is an example of the simplest program for sending commands through the console and displaying the results.
```python
from rconnet.rconbf2142.default import Default

address, password, port = ("127.0.0.1", "super123", 4711)

with Default(address, password, port=port) as rcon:
    print("Connected.")
    while True:
        try:
            command = input("")
            print(rcon.rcon_invoke(command))
        except Exception as error:
            print(error)
            break
print("Bye")
```
