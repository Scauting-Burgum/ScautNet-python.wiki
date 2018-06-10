The `Filter`-class is used inside a pipeline in converting data.

# Methods
## `Filter.kill`
This method can be used to stop the filter's threads.
## `Filter.start`
This method starts the filter's threads.
# Properties
## `Filter.alive`
Returns `True` if the filter's threads are alive and `Filter.kill` hasn't been called,  
otherwise returns `False`.
## `Filter.receiving_thread`
The thread that processes data coming from the connection.
### Requirements
* Inherits from `threading.Thread`
* A queue; `receiving_thread.queue`
## `Filter.sending_thread`
The thread that processes data going to the connection.
### Requirements
* Inherits from `threading.Thread`
* A queue; `receiving_thread.queue`
# Implementation
See (the following section of the readme)[1]

[1]: https://github.com/Scauting-Burgum/ScautNet-python#creating-the-common-code "Readme section on creating a filter"
