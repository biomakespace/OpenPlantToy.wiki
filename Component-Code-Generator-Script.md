# Configuration Options

All preprocessing configuration which applies to all components is included in this section. This should be probably be moved to a configuration file, shared with other parts of the codebase, as an improvement [#4](https://github.com/biomakespace/OpenPlantToy/issues/4).

## Header files

This is an array of strings, which are the names of any header files to be included. For each element `"A"` in this array, a line `include <A.h>` will be added into the preprocessing section of the component code file generated.

Currently the only header file used is for the Arduino [SoftwareSerial](https://www.arduino.cc/en/Reference/softwareSerial) library.

## Serial connections

Pins for serial ports used over and above the hardware serial port are specified in this dictionary. Each key in the dictionary should be a unique number, as a string, and the value should be another dictionary. This inner dictionary should contain two keys, `"Rx"` and `"Tx"`, whose values should be unique pin numbers. Naturally this uniqueness _includes_ any pins used for LEDs or other control inputs/outputs to the components - all pins should used uniquely.

Currently two different pairs of SoftwareSerial pins are defined, but only the first pair is currently used.

## Variables for define directives

A list of variables used for define directives follows, which includes a few parameters which may need tuning in a future version of the toy.

Probably the toy will benefit from an increase in the  `baud_rate` ([`baudRate`](https://github.com/biomakespace/OpenPlantToy/wiki/Component-Code#uniform-across-all-components) in the component code) in future, which will reduce the latency of communication between all devices, thereby making the toy more responsive and more fun to use overall. It will be necessary to update this in the [controller code](https://github.com/biomakespace/OpenPlantToy/wiki/Controller-Code#setting-up-the-serial-port) also.

If the baud rate is increased in the future, the `transfer_latency` ([`transferLatency`](https://github.com/biomakespace/OpenPlantToy/wiki/Component-Code#uniform-across-all-components) in the component code) will probably be able to be decreased, since each byte should take a little less time to transfer. This will further increase the responsiveness of the circuit.

Similarly, a baud rate increase should result in a faster "end to end" communication time for the whole circuit, enabling a decrease in `response_wait` ([`responseWait`](https://github.com/biomakespace/OpenPlantToy/wiki/Component-Code#uniform-across-all-components) in the component code).

Any other used pins which are uniform across all components can also be defined here. Currently the pin number for the reset light is defined (this is always 13 for Arduino nanos) and the pin for the positive side of the LED.

# Circuit Elements

This section sets a single variable `elements` which is an array of dictionaries, each dictionary containing the details of a circuit element. Each dictionary contains configuration options that can vary per element, and can vary which code is included for each component and how each component behaves. The dictionary currently requires four key value pairs.

* `name` : this is a human readable name for the component, but is not currently used for anything except making this dictionary clearer [#5 to improve this](https://github.com/biomakespace/OpenPlantToy/issues/5)
* `code` : this is the string unitId for the component, currently three alphanumeric characters in length by convention (and in any case these characters must be representable in ASCII since this is the encoding used for serial communication)
* `serial` : this is the integer number of serial ports used by the device, _including the hardware port_ and so must be at least 1
* `led` : boolean expressing whether the component will have an LED connected to it, used to optionally include code to turn the LED on and off

As the toy expands and different circuits are built, this list of key value pairs will probably have to be expanded, for example adding a new peripheral device (like a buzzer) to some components would probably necessitate a new key to optionally include the code relating to that peripheral.

# Templates

The bulk of the code used for each component is completely uniform across all components, so it makes sense to import this from an external file. Some code is uniform across all components in which it is used, but it is not used for all components, so the same applies. Any such code (snippets) should be imported in this section.

Currently the main part of the code, located in the file template.ino in the same directory as the script, and a snippet to control an attached LED, located in the file led_snippet.ino in the same directory, are the only two included. [#6](https://github.com/biomakespace/OpenPlantToy/issues/6) was opened to tidy this up by moving these templates to a subfolder.

Note that adding a new code template here would almost certainly require a few changes to the rest of the script, particularly in the parts that control when to use each template and how to insert it into the file, so it probably doesn't make sense to move this into a configuration file.

# Define Directives

All the define directives to be added to the preprocessing section of each component's code are moved here into one dictionary, and any numeric types are converted to strings for each of writing them out. The keys are exactly how the symbols will appear in the generated code, so should usually be in camel case and should match the symbols actually used in the code in template.ino.

There is an improvement to be made here, in that it is wasteful to define the variables in one place and then move them later in this dictionary. Probably all of the work should be done in one go, especially if the definitions are moved out into a configuration file [#11](https://github.com/biomakespace/OpenPlantToy/issues/11).

Note that the SoftwareSerial pins are not included here and are included in their own dictionary since it is not guaranteed that each component will need to have all SoftwareSerial pins defined.

# Variable Declarations

Any variables which need to be used in the component code should be included here. They will be added before the `setup` function to ensure that they are definitely declared, but also that they are declared precisely once.

## Required

Here an array `required_variables` is defined each of whose elements represents one variable that must be declared for each component. Each element of this array is a dictionary with two keys: `"type"`'s value is a string that will be the type of the variable in C++ format (i.e. `int`, `float`, `String`, etc...); `"name"`'s value is the variable name as a string.

## Conditional

Here a dictionary `conditional_variables` is defined which contains sets of variables that are only declared in a component if certain conditions are met as specified by the component's configuration in the [`elements` array](https://github.com/biomakespace/OpenPlantToy/wiki/Component-Code-Generator-Script#circuit-elements).

The value of each key is an array of dictionaries, each element of this array containing a `"type"` and `"name"` key as explained in the previous section.

The keys of the `conditional_variables` dictionary should match keys in the dictionaries in the elements array. The value of the keys in the latter should evaluate to `True` if the set of variables corresponding to the key should be included in the component's code, and `False` otherwise.

Currently the only key included is `"led"` which is used to define variables used by the code snippet which controls the LED, whose corresponding variables' inclusion is only required if the component is actually going to be connected to an LED.

# Code Replacements

Depending upon the configuration of each component, there may be sections of code which need to be included for some components and not for others. The `replacements` dictionary contains such code snippets.

The keys of the dictionary are strings that ideally should represent what the code is used for. The values are dictionaries containing one key "tag" whose value is the placeholder in the template that will be replaced by the code snippet and another key "code" whose value is the code snippet (as a string) that will replace that placeholder.

The convention for the format of the placeholders in the template files is `//<SOME_TEXT>` where SOME_TEXT matches the key in the `replacements` dictionary used for this code replacement.

If there are any conditional variables declared specifically for use in a certain code snippet, it is recommended that the key used for the code replacement in `replacements` and the key used for those variables in `conditional_variables` match.

For example, the only optional code block currently included is to switch an LED light on and off. The key in the `replacements` dictionary for this block is `"led"` and the placeholder in the main template template.ino is `//<LED>`. Additionally there are two variables used only in the LED switching code block which are included in the `conditional_variables` dictionary also against the key `"led"`.

# Code Generation Loop

The final for loop takes all of the information provided/gathered above and uses it to actually produce the source code for the circuit components.

Note that each operation that adds new lines to the source code appends those lines to the _top_ of the code template, so lines added _earlier_ in the loop will appear _later_ in the component code. This is important when considering the order in which things need to be declared/defined/used.

## SoftwareSerial class declarations

TODO: this part of the code needs revising, so write the documentation after this is done

## unitId define directive

An additional `#define` directive is added to the code during this loop for the unitId. It is necessary to set this up as part of the loop since it takes a different value for every component and therefore cannot be set up earlier.

## SoftwareSerial pin define directives

The two nested for loops which set up the definitions for the pins used for the software serial ports are worth unpacking. 

Recall that the the `element` dictionary (taken from the `elements` array) includes a key "serial" whose value is the number of serial ports required  including the hardware port. The outer for loop thus adds define directives for `element[ "serial" ] - 1` serial ports' worth of pins.

The inner for loop then looks at the key value pairs of the dictionary corresponding to each required software serial port from the `serial_pins` dictionary which are of the form "Rx" : number1 and "Tx" : number2. For these two key value pairs it adds lines to the component code of the form `#define softwareSerialRxi number1` and `#define softwareSerialTxi number2` where `i` is the (zero indexed) number of the software serial port.

## File creation

The component code generation script saves the component code out to a .ino file whose name is the component's unitId, in a subfolder whose name is also the unitId. So the component code for a unit with unitId EX1 would be saved in ./EX1/EX1.ino.

Note that the script first check if the folder ./unitId exists and creates it if it does not. The script then writes the code out to the indicated file and will overwrite any existing code in this file. 