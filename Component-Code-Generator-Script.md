# Configuration Options

All preprocessing configuration which applies to all components is included in this section. This should be probably be moved to a configuration file, shared with other parts of the codebase, as an improvement (TODO: open an issue for this).

## Header files

This is an array of strings, which are the names of any header files to be included. For each element `"A"` in this array, a line `include <A.h>` will be added into the preprocessing section of the component code file generated.

Currently the only header file used is for the Arduino [SoftwareSerial](https://www.arduino.cc/en/Reference/softwareSerial) library.

## Serial connections

Pins for serial ports used over and above the hardware serial port are specified in this dictionary. Each key in the dictionary should be a unique number, as a string, and the value should be another dictionary. This inner dictionary should contain two keys, `"Rx"` and `"Tx"`, whose values should be unique pin numbers. Naturally this uniqueness _includes_ any pins used for LEDs or other control inputs/outputs to the components - all pins should used uniquely.

Currently two different pairs of SoftwareSerial pins are defined, but only the first pair is currently used.

## Variables for define directives

A list of variables used for define directives follows, which includes a few parameters which may need tuning in a future version of the toy.

Probably the toy will benefit from an increase in the  `baud_rate` ([`baudRate`](https://github.com/biomakespace/OpenPlantToy/wiki/Component-Code#uniform-across-all-components) in the component code) in future, which will reduce the latency of communication between all devices, thereby making the toy more responsive and more fun to use overall. It will be necessary to update this in the (controller code)[TODO: add link] also.

If the baud rate is increased in the future, the `transfer_latency` ([`transferLatency`](https://github.com/biomakespace/OpenPlantToy/wiki/Component-Code#uniform-across-all-components) in the component code) will probably be able to be decreased, since each byte should take a little less time to transfer. This will further increase the responsiveness of the circuit.

Similarly, a baud rate increase should result in a faster "end to end" communication time for the whole circuit, enabling a decrease in `response_wait` ([`responseWait`](https://github.com/biomakespace/OpenPlantToy/wiki/Component-Code#uniform-across-all-components) in the component code).

Any other used pins which are uniform across all components can also be defined here. Currently the pin number for the reset light is defined (this is always 13 for Arduino nanos) and the pin for the positive side of the LED.

# Circuit Elements

# Templates

# Define Directives

# Variable Declarations

## Required

## Conditional

# Code Replacements

# Code Generation Loop

## SoftwareSerial class declarations

## unitId define directive

## SoftwareSerial pin define directives