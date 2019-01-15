# Configuration Options

## Header files

This is an array of strings, which are the names of any header files to be included. For each element `"A"` in this array, a line `include <A.h>` will be added into the preprocessing section of the component code file generated.

Currently the only header file used is for the Arduino [SoftwareSerial](https://www.arduino.cc/en/Reference/softwareSerial) library.

## Serial connections

Pins for serial ports used over and above the hardware serial port are specified in this dictionary. Each key in the dictionary should be a unique number, as a string, and the value should be another dictionary. This inner dictionary should contain two keys, `"Rx"` and `"Tx"`, whose values should be unique pin numbers. Naturally this uniqueness _includes_ any pins used for LEDs or other control inputs/outputs to the components - all pins should used uniquely.

Currently two different pairs of SoftwareSerial pins are defined, but only the first pair is currently used.

## Variables for define directives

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