# Preprocessing

## `include`s 

Since all components will need at least two serial ports (in some future cases three may be needed) [SoftwareSerial.h](https://www.arduino.cc/en/Reference/SoftwareSerial) is included.

## `define`s

There are a few key definitions included in each file, most of which will be uniform across all components but some of which will be component specific.

### Uniform Across All Components

* `softwareSerialRxy` defines the pin number used for the receive  connector of the (y+1)th software serial port
* `softwareSerialTxy` defines the pin number used for the transmit connector of the (y+1)th software serial port
* `ledPin` defines the pin number to which the positive side of an LED would be connected (if present)
* `resetLight` the reset light is always on pin 13 for Arduino Nanos, but we define it here to avoid using [magic numbers](https://en.wikipedia.org/wiki/Magic_number_(programming)) in the code
* `transferLatency` is a number of milliseconds that we wait for each character in a message transmitted via serial (this is explained in a bit more detail below)
* `baudRate` defines the baud rate for every serial port (equivalent to bits per second for Arduinos)
* `responseWait` defines (approximately) the number of milliseconds for which the device waits for a response from a connected device (explained in a bit more detail below)

### Specific to a component

* `unitId` defines the unique three letter string identifier for the unit

## Declarations

Currently all declarations made here are shared across all components and are used by all components' code.

* Integer `waitCounter` is used to count the number of seconds the component has been waiting for a message from a connected component ([see how this variable is used](https://github.com/biomakespace/OpenPlantToy/wiki/Component-Code#receive-input-from-the-upstream-serial-port-if-connected))
* Boolean `isUpstream` is used to keep track of whether this component thinks an upstream component is connected to it ([see how this variable is used](https://github.com/biomakespace/OpenPlantToy/wiki/Component-Code#receive-input-from-the-upstream-serial-port-if-connected))
* Boolean `confirmReceived` is actually no longer used, and needs to be removed [#1](https://github.com/biomakespace/OpenPlantToy/issues/1)
* String `thisConnection` is used as an intermediate variable when constructing a response to pass back to the controller ([see how this variable is used](https://github.com/biomakespace/OpenPlantToy/wiki/Component-Code#code-explanation))
* String `passData` holds all data received from or to be transmitted via a serial port
* Integer `charIndex` is a helper variable used when parsing instructions from the controller ([see how this variable is used](https://github.com/biomakespace/OpenPlantToy/wiki/Component-Code#code-explanation))
* SoftwareSerial `upstreamSerial(...)` is the object representing the upstream serial connection

# `setup` Section

The setup part of the code has only three responsibilities.

* Set an initial value of `true` for `isUpstream`, thereby assuming a component is connected upstream
* Starting communication on the "hardware" serial port and waiting for the serial port to become open
* Starting communication on the software serial port

Note that the inbuilt [Serial](https://www.arduino.cc/reference/en/language/functions/communication/serial/) object is used for the hardware serial port. This object will evaluate to false when communication is not open, so `!Serial` will return true until communication is open.

# `loop` Section

We can divide the loop part of the component code into  6 major sections.

* Receive input from the downstream serial port
* Parse and act on input, if required
* Pass the message upstream
* Receive input from the upstream serial port, if connected
* Modify the message if received with additional unit/connection information, or construct a new message otherwise
* Pass the message downstream

## Receive Input from the Downstream Serial Port

The component simply waits in the first `while` loop until data becomes available at the downstream serial port (`Serial`), [indicated by](https://www.arduino.cc/reference/en/language/functions/communication/serial/available/) `Serial.available() != 0`.

It's worth looking in a bit of detail at the loop that actually reads in the data from the downstream serial port, which will be similar for the upstream serial port. 

The data will be stored in the `passData` variable, which is set to the empty string at the start of the loop. 

It is a `while` loop which runs until `Serial.available()` returns to a value of zero, [signifying that no more data is available to be read](https://www.arduino.cc/reference/en/language/functions/communication/serial/available/).

The first and last lines of the loop use the [`digitalWrite`](https://www.arduino.cc/reference/en/language/functions/digital-io/digitalwrite/) function to toggle the reset light on the unit on and off respectively (note the definitions of the built in constants [`HIGH` and `LOW`](https://www.arduino.cc/reference/en/language/variables/constants/constants/)) This is useful during prototyping since it gives a visual clue that data are being received. This may also be of interest when the device is no longer a prototype to give a visual representation of the signal being passed along the chain and thereby make the device more visually stimulating, or it may be removed entirely. Be aware that removing these lines will affect the timing of each loop, and it may be necessary to alter `transferLatency` is compensate.

A single character is read from the Serial port buffer with the method [`Serial.read()`](https://www.arduino.cc/en/Serial/Read). This method returns an integer, which must be cast to a character with the use of `char(...)` before concatenating it to the `passData` String.

The inbuilt [`delay(...)`](https://www.arduino.cc/reference/en/language/functions/time/delay/) function then pauses the code for the time period set by the `transferLatency` constant. This is necessary because we cannot always guarantee that the serial port will be able to pass characters of the message more quickly than this loop runs. If an iteration of the loop is shorter in wall clock time than how long it takes to transmit a single character, the loop may reach the loop condition after all characters in the buffer have been removed & while another character is being transmitted (whereupon `Serial.available()` will return 0), and therefore end the loop without receiving the full message. The delay should be used to avoid this occurrence.

[#2](https://github.com/biomakespace/OpenPlantToy/issues/2) has been opened to investigate using (a) stop character(s) to indicate when the message is finished, so the code could keep trying until this/these character is/are received instead of assuming no more characters are supposed to be sent after receiving nothing after waiting for the latency period.

## Parse and act on input, if required

### Format of Messages Passed Upstream

The format of the messages that are passed upstream from the controller to the devices can be found in the [controller code documentation](https://github.com/biomakespace/OpenPlantToy/wiki/Controller-Code#the-response-variable-and-how-it-is-used).

## Pass the message upstream

The unaltered message from downstream is then passed upstream using the [`print(...)`](https://www.arduino.cc/en/Reference/SoftwareSerialPrint) method available in the SoftwareSerial class. 

This is necessary since the message from the controller may contain instructions on which multiple components must act and we can't make any assumptions about the order in which components are connected, so should pass all instructions downstream. In principle it is possible to remove the instruction for the current component if any has been given, but the overhead of manipulating the string may invalidate any reduction in the overhead of communicating unnecessary characters down the chain [#3](https://github.com/biomakespace/OpenPlantToy/issues/3).

## Receive input from the upstream serial port, if connected

While the loop to actually read in the message form the upstream serial port is almost identical to the [downstream](https://github.com/biomakespace/OpenPlantToy/wiki/Component-Code#receive-input-from-the-downstream-serial-port), it's worth looking in a bit of detail at the additional logic around the upstream serial port. The situation is trickier with the upstream serial port than with the downstream serial port. In the latter case if nothing is connected here then the component is not actually a part of the circuit and does not actually need to take any actions, so it is reasonable to wait indefinitely for input. However a component can legitimately not have anything connected to its upstream serial port - this occurs when the component is the last one in the circuit.

Thus a component cannot wait indefinitely for a message on the upstream serial port. It is necessary to select an amount of time for a component to wait for such a message, which will naturally be a trade off and may require tweaking for different circuit setups. If the wait time is too short, the circuit as a whole will be responsive but the component may miss a message if the upstream chain is quite long and there is a legitimate long delay in receiving a message which may cause inconsistent behaviour [(this possibility is also accounted for in the design of the controller code)](https://github.com/biomakespace/OpenPlantToy/wiki/Controller-Code#the-inertia-variable). If the wait time is too long, the chances of missing messages is reduced but the circuit as a whole will be slow to respond to change in connections.

To try to get "the best of both worlds" as much as possible, the component will try to keep track of whether another component is connected to its upstream serial port in the variable `isUpstream`. The component will then only wait for a message from upstream if `isUpstream` is true _and_ if nothing is present in the upstream serial buffer (i.e. `!upstreamSerial.available()`, since clearly something is connected if a message has been received).

The above two conditions are used in the `while` loop condition along with the condition `waitCounter < responseWait`, where `waitCounter` is incremented in the loop after a delay of 1 millisecond. Implementing the delay in this way, instead of just having a delay of `responseWait` milliseconds if the two conditions are met, is another tactic to reduce latency. If the message starts to come in while the component is waiting for input, in this way the maximum latency between the message coming and the component starting to read the message is 1 millisecond, instead of `responseWait` milliseconds as it would be in the implementation not used.

There follows an if statement which sets the value of `isUpstream` based on whether any message has been received in the upstream serial port, so the component will know whether it should wait for input from this port on the next iteration of `loop`.

Finally there is a `while` loop that actually reads the input from the port character by character.

There are a few possible improvements to investigate here:

* It may make sense to wrap the entire first `while` loop in an `if` statement based on the value of `isUpstream` since this variable cannot be changed in the while loop.
* There is potentially a small delay between the `if` statement which sets `isUpstream` and the `while` loop where the input is read, in which a message could be sent, resulting in a message being read but the component thinking nothing is available upstream (i.e. inconsistent behaviour). Probably the two should be combined.
* Probably the if statement could be replaced by setting the value of `isUpstream` directly from `upstreamSerial.available()`.

## Modify the message if received with additional unit/connection information, or construct a new message otherwise

### Format of Messages Passed Downstream

In order to understand the way the message is manipulated/constructed here, first it is necessary to understand the format of the message. The message will be in the format:

`unitId1;unitId1-unitId2,unitId2-unitId3,...,`

unitId1, unitId2, etc... will be replaced by the unitId strings defined in each component's preprocessor directives. 

The first unitId, before the semicolon, is the the unitId of the component immediately upstream which just sent the message. This is required so that the component which receives the message knows to which component it is connected upstream.

After the semicolon is a comma separated list of connections between components. Each connection is given in the format unitId1-unitId2, that is two unitIds separated by a hyphen, where the leftmost unitId (unitId1 in this example) is the _downstream_ unit of the pair and the rightmost unitId (unitId2 in this example) is the _upstream_ unit of the pair.

This is explained in detail with an [example circuit below](https://github.com/biomakespace/OpenPlantToy/wiki/Component-Code#example-circuit).

### Code Explanation

If the String `passData` contains any content, then the component did receive a message from an upstream component.

In this case, the (index of the) semicolon is found in the message using the [`indexOf`](https://www.arduino.cc/reference/en/language/variables/data-types/string/functions/indexof/) method of the String class. Everything before this index is thus the unitId of the component immediately upstream.

A string description of the connection between the upstream component and this component is then generated, getting the unitId of the upstream component using the [`substring`](https://www.arduino.cc/reference/en/language/variables/data-types/string/functions/substring/) method of the String class. According to the format defined above, this takes the form [this unitId]-[upstream unitId].

The message to be passed downstream is then constructed as the current unitId concatenated with everything from the message received from the semicolon rightwards (inclusive of the semicolon) concatenated with the description of the connected formed in the previous step finally concatenated with a comma.

If `passData` contains no content whatsoever, no message was received from upstream and the component must assume that is the furthest from the controller (in this branch of the circuit). This controller must therefore construct its own message to start the chain of message passed downstream to the controller. Since this controller doesn't have any upstream connections to report, all it must do is concatenate its unitId with a semicolon.

### Example Circuit

Suppose we had the following chain of components (unitIds between pipe characters):

|EX1|=|EX2|=|EX3|=|CONTROLLER|

The component with unitId EX1 will not receive any message from upstream, so will construct a new message "EX1;" and pass this downstream to the component with unitId EX2.

The component with unitId EX2 will receive the message "EX1;" from upstream. This component will then extract the upstream unitId "EX1" and form from this the connection description "EX2-EX1". Finally this will be packaged into a string "EX2;EX2-EX1," and passed downstream.

The component with unitId EX3 will receive from upstream the message "EX2;EX2-EX1,". The upstream unitId "EX2" will be extracted and used to form the connection description "EX3-EX2". Then a message will be constructed from this components unitId, the list of upstream connection descriptions and the newly generated connection description "EX3;EX2-EX1,EX3-EX2,". This will be passed downstream to the controller.

## Pass the message downstream

The updated message will be saved into `passData` which is sent downstream with the `print` method of the Serial object.