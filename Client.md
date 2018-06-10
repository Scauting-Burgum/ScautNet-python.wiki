A class to ease communication through sockets.

# Methods
## `__init__`
Creates a client with the provided hostname and port.
### Arguments
* `hostname`; the hostname of the server to connect to.
* `port`; the port through which to connect to the server.
## `get_pipeline`
Creates a pipeline for the client.
## `kill`
Kills the client and it's pipeline.
# Properties
## `sending_queue`
The queue which contains the data to be sent to the server.
## `receiving_queue`
The queue which contains the data that has been received from the server.
## `alive`
Returns `True` if the client is running and `kill` hasn't been called.
# Implementation
Check the [readme].

[readme]: https://github.com/Scauting-Burgum/ScautNet-python#client "Read the readme"
