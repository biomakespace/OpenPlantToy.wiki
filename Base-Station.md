# Idea

While the base station is just another Arduino unit, it is unique among the Open Plant Toy hardware. The base station should be plugged into the computer's USB port before the control program is initialised - for this reason an Arduino with a USB port should be used for the base station. If the base station is removed from the computer while the program is running, it is likely that the program will crash so it should not be removed until the program has been closed. The first unit in the circuit is then connected to the base station.

# Software Functions

## Recording The Current Circuit Configuration

In addition to acting as a 'hardware' buffer between the computer's USB port and the UART communication employed by the components, the base station acts as a buffer also in a programming/messaging sense.

'Pinging' the components to collect the connectivity data is handled independently by the base station. On a regular interval (`POLLING_INTERVAL`, ms) the base station will send the instructions in the `lastReceivedCommand` buffer upstream to the components. This will prompt to the components to respond as described on the [Component code page](https://github.com/biomakespace/OpenPlantToy/wiki/Component-Code).

The responses of the components will trickle down to the base station and be stored in the `upstreamMessage` buffer. When an 'end of response' character is found (`MESSAGE_TERMINATOR`), as indicated by the `upstreamMessageWaiting` function, then this message will be parsed out of the buffer (`extractUpstreamMessage`) into the `upstreamMessage` array.

The message received may be one of two types. The message may be the unit identifier of the downstream-most component (the one adjacent to the base station), or the message may detail a connection between two components. The code detects into which category the current message falls by looking for a dash character `-`, since this should only occur in the latter case.

In the former case, the unit identifier is called the _root component_ of the circuit and it is stored in the `currentRoot` buffer. 

In the latter case the the connection details are added to the `currentResponses` buffer. To minimise the processing overhead required when passing the connection details back to the computer the connection details are stored in this buffer already in JSON-friendly format, in fact in an array, hence when the connection details (like "ID1-ID2") are added to the buffer they are wrapped in `"` and a suffixed with a comma (ready for the next element).

## Responding to Requests from the Computer

Bytes coming in to the downstream serial port are stored in the `downstreamBuffer`. When `downstreamMessageWaiting` indicates that a complete message has been received in the buffer (the message is again terminated with `MESSAGE_TERMINATOR`) the Arduino will run the function it will be parsed out into `downstreamMessage` by the function `extractDownstreamMessage`.

This happens in the `handleDownstreamMessage` function where all logic for responding to requests from the computer should be kept. Currently the contents of `downstreamMessage` will be compared to a series of pre-programmed 'commands' which the base station 'understands' and an action will be taken when the message is found to match one of these commands.

Two commands are currently supported (written below without the message termination character). Commands are programmed in in the function `setupFixedDownstreamMessages`.

`WHOGOESTHERE` (stored in `identifyRequest`) is used to identify positively the base station. The base station will respond with JSON `{"msg":"OPENPLANTTOY"}` (`identifyResponse`).

`LATEST` (stored in latestRequest) is used to ask for the latest connection details. The details are sent from the function `sendCircuitInformation`, as JSON `{"root":"ID1","connections":["ID1-ID2","ID2-ID3",...]}" where `ID1` is the root component here and the key `connections`' value is an array of strings representing connections, as explained above.

Any message sent to the base station which is not recognised as a pre-programmed command is assumed to be an instruction for the components and is stored in the `lastReceivedCommand` buffer.

## Current/Previous Root/Responses

The root component/connection information is assembled dynamically and 'bit by bit' after the polling is initiated. Hence it cannot be guaranteed that the 'currentRoot' and 'currentResponses' buffers contain accurate/useful information at any time - until the polling time is over, at which point the information is as accurate as it is going to get. The information in these buffers hence cannot just be reported to the computer on request.

To overcome this issue buffers `previousRoot` and `previousResponses` are defined, and at the initiation of the next `polling` the contents of `currentRoot` and `currentResponses` are moved into these buffers (respectively) before the current buffers are cleared. Then, when a request is made for the circuit connectivity, the information in the previous buffers is sent. Since this information is always available (at least, after the first polling has been completed) the period of polling by the base station can be decoupled from the period with which the computer requests circuit information.

## Sending Commands to the Components

When the computer wishes to update the components with new commands, for example when the correct circuit has been achieved, the command string is sent to the base station (as is, except for the message termination character at the end) and the base station stores this in the `lastReceivedCommand` buffer.

This command string is sent upstream to the components at the start of each polling, and is the cue for the components to send their ids to the next unit to initialise the gathering of connection information.