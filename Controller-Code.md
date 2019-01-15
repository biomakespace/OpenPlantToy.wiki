Control and analysis of the circuit is currently handled by [this Python script](https://github.com/biomakespace/OpenPlantToy/blob/develop/control/check_circuit.py) (develop branch), and provides (debug level) command line output only. Since the code is reasonably well commented, this documentation entry will focus on higher level concepts that can't easily be conveyed in the code comments, formats required for certain inputs/outputs and future work to be done.

# Function `parse_tree`

This function is used to convert from the string representation of the function reported to the controller unit by the circuit components to the scripts internal representation of the tree of connections.

The input string format is `"EX1-EX2,EX2-EX3,...,"` (note the required trailing comma) where `EX1`, `EX2`, `EX3`, etc... are the unique unitIds of the circuit components. Note from the [component code documentation](https://github.com/biomakespace/OpenPlantToy/wiki/Component-Code#format-of-messages-passed-downstream) that the message received from the circuit actually includes a prefix like `EX1;` - the script must ensure that this is removed before passing input to the `parse_tree` function.

The format returned is an array of two element arrays of unit connections, each two element array representing a single connection in the circuit from the input string. For example, and input string `"EX1-EX2,EX2-EX3,"` should generate output `[["EX1","EX2"],["EX2","EX3"]]`. This is an array containing two arrays, each sub array contains two string elements which are the unitIds of the circuit components between which the represented connection is.

There is no error checking in this function, for example for malformed strings or for missing/excessive "-"/"," characters. Errors are currently expected to be caught and handled by the caller.