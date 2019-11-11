Control and analysis of the circuit is currently handled by [this Python program](https://github.com/biomakespace/OpenPlantToy/tree/develop/Software/control). The program spins up a very simple web server on port 12221, which serves two pages (/select-serial and /check-circuit) and a few APIs required to populate those pages. Run the file run.py and go to localhost:12221 (this redirects to /select-serial) to get started.

Since the code is reasonably well commented, this documentation entry will focus on higher level concepts that can't easily be conveyed in the code comments, formats required for certain inputs/outputs and future work to be done.

# Circuit representation format

Within the Python script, a circuit is represented as an array of two element arrays of unit connections. Each two element sub-array represents a single connection in the circuit from the input string. The two elements arrays are _directional_, i.e. the order of the elements represents the order of connection in real life. This is necessary since, naturally, a correct genetic circuit does not just have the correct elements connected to each other pairwise but the connections must also in the correct order.

Suppose we have the following circuit, where the unitIds are between the pipe characters:

    |EX3|=|EX2|=|EX1|=|CONTROLLER|  
    <--UPSTREAM      DOWNSTREAM-->

_Upstream_ is defined in this context as being further from the controller. _Downstream_ is thus closer to the controller. The representation of this circuit in the Python script would be `[["EX2","EX3"],["EX1","EX2"]]` - the upstream component of each connected pair is the first element of the array (index 1), and the downstream component the zeroth element of the array (index 0). The order of the subarrays within the containing array is not important, and this order should have no affect on the results of any code which processes such a connection list.

Another example, to show that multiple connections to a single unit can easily be taken into account:

    |EX4|=|EX2|=|EX1|=|CONTROLLER|  
            |
          |EX3|

The Python representation of this circuit would be `[["EX2","EX4"],["EX2","EX3"],["EX1","EX2"]]`. The two units which are connected to `EX2` on the upstream side mean that there are two subarrays in which `EX2` is the zeroth element, one for each connection.

# Function `parse_tree`

This function is used to convert from the string representation of the function reported to the controller unit by the circuit components to the scripts internal representation of the tree of connections.

The input string format is `"EX1-EX2,EX2-EX3,...,"` (note the required trailing comma) where `EX1`, `EX2`, `EX3`, etc... are the unique unitIds of the circuit components. Note from the [component code documentation](https://github.com/biomakespace/OpenPlantToy/wiki/Component-Code#format-of-messages-passed-downstream) that the message received from the circuit actually includes a prefix like `EX1;` - the script must ensure that this is removed before passing input to the `parse_tree` function.

The format returned is an array of two element arrays of unit connections, as described in the above [specification](https://github.com/biomakespace/OpenPlantToy/wiki/Controller-Code#circuit-representation-format). For example, and input string `"EX1-EX2,EX2-EX3,"` should generate output `[["EX1","EX2"],["EX2","EX3"]]`. This is an array containing two arrays, each sub array contains two string elements which are the unitIds of the circuit components between which the represented connection is.

There is no error checking in this function, for example for malformed strings or for missing/excessive "-"/"," characters. Errors are currently expected to be caught and handled by the caller.

# Function `tree_match`

This function tests two internal representations of circuits for equality, and returns a boolean (`True` if equal, `False` if not equal). If thus takes two arrays of connections [(as described above)](https://github.com/biomakespace/OpenPlantToy/wiki/Controller-Code#function-parse_tree) as arguments.

The function starts by assuming that there is a match. Two initial checks are performed - if either array of connections is of length zero, `False` should be returned; if the length of the two arrays of connections does not match, `False` should be returned.

If both of the above checks return `True` the function will go on to check the input arrays element by element. This is done with nested `for` loops, where the function attempts to find any element in the second array passed as an argument that matches the element in the first array passed as an argument, for each element in the first array. Note that, since the order of the elements in the two element arrays representing each connection represents the direction of the connection between the two circuit elements, the order of the elements is important. This is respected by the comparisons performed in the function, so `["EX1","EX2"]` will be treated as matching `["EX1","EX2"]` but not `["EX2","EX1"]` for example. There are some efficiency improvements that could be made to the nested for loops with some `break`/`continue` statements if a match is not found [#10](https://github.com/biomakespace/OpenPlantToy/issues/10).

# General Configuration

Following the function definitions there are some items of general configuration, some of which are vital for the correct behaviour of the script or tuning the behaviour of the script. There are also quite a few improvements that could be made here to make the script a bit more flexible and robust.

## The `inertia` variable 

There are some timing issues with the component code which means that the correct circuit will occasionally report an incorrect or malformed string. Until these can be better resolved, this variable has been introduced which controls how many consecutive incorrect responses must be received by the controller code before it actually considers the circuit to be incorrect. In the current version of the script this variable is set to 2, so the script must receive three consecutive incorrect responses before doing anything about it.

There is a trade off to be made around this value - too low a number will cause the circuit to occasionally behave as though it is not correctly connected even when it is; however increasing the number will cause the circuit/script to respond more sluggishly to changes in the circuit and risks frustrating the user of the toy.

## Setting up the serial port

Currently the serial connection is set up in an inflexible/hard coded way in the line `serial1 = serial.Serial( "/dev/ttyUSB0" , 4800 , timeout=1 )`. The first string argument has to be manually edited each time the device name for the circuit element connected to the controller by serial port changes (issue [#7](https://github.com/biomakespace/OpenPlantToy/issues/7)), and additionally no allowance is made for Windows/Mac computers (issue [#8](https://github.com/biomakespace/OpenPlantToy/issues/8)).

## The `correct_circuit` variable

This variable contains the internal representation of the circuit in the [specified format](https://github.com/biomakespace/OpenPlantToy/wiki/Controller-Code#circuit-representation-format) that is considered "correct", against which the circuit reported by the circuit components will be checked. Ideally this should be moved to an external configuration file, and some thought needs to be put into the most user friendly format to use for the circuit in this file and how to convert that into the internal format [#4](https://github.com/biomakespace/OpenPlantToy/issues/4).

## The `response` variable and how it is used

This variable contains the string that will be sent to the circuit components from the controller. It will contain instructions for the components to take certain actions, generally in response to the circuit being correct or incorrect. 

The format of the string is quite straightforward. It is a list of pairs of values, each pair being separated by a semicolon ";". Note that a trailing semicolon is required, even for a single value. Each pair of values contains a unitId, followed by a comma ",", followed by a message for that unitId. Currently the message can only be `"ON"` or `"OFF"`, and is used to toggle an LED light on/off, but other types of output may be required in the future.

As an example, if the device with unitId `EX1` should turn on an LED light connected to that component, the part of the message indicating this would read `EX1,ON;`. Similarly if the LED light should be off, this part of the message would be `EX1,OFF;`. If no other components have LEDs or similar to be toggled on or off, these would be the _whole_ messages sent upstream.

The current setup is quite inflexible - the message when the circuit is correct/incorrect is hardcoded into the program. Ideally, this should be brought out into the configuration file as a list of messages to be sent and to which components to send them based on certain conditions met in the program [#4](https://github.com/biomakespace/OpenPlantToy/issues/4) and [#9](https://github.com/biomakespace/OpenPlantToy/issues/9).

# Main Loop

The final part of the script is an infinite loop which sends instructions to the connected circuit component, then awaits a response. There is little say over and above the existing code and comments, except: there is currently a lot of information printed to the terminal which is currently used for debugging and which should probably be replaced by a readout in some form of GUI (TODO: open a project for this); the error handling is not very elegant and there is a lot of scope for improvement, for example if circuit becomes completely disconnected (TODO: open a project for this).