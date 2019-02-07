Diagrams illustrating the correct way to connect the components are available in the [connection_diagrams folder](https://github.com/biomakespace/OpenPlantToy/tree/master/connection_diagrams).

Note that (currently) the component which is first in the chain is connected directly to the controlling computer and therefore has a slightly different connection configuration than later components. A future development should be to use the Arduino Uno as the first connection and as the interface between the controlling computer and the chain of components, both to unify the form of the connections used for each component and to improve the robustness of the device. Currently if the first component is completely unplugged from the controlling computer, the controller script will crash with an error.

There are also different versions of the connection diagram for components which have an LED connected and those which don't, since the former diagram obviously needs to include the LED connections. The resistance of the resistor in the LED connections is not specified - be sure to use one suitable for the LED being used.

Thus these are the four different connection diagrams that are currently used for the components:

* [First component in the circuit, no LED connected](https://github.com/biomakespace/OpenPlantToy/blob/master/connection_diagrams/first_component.svg)
* [Not the first component in the circuit, no LED connected](https://github.com/biomakespace/OpenPlantToy/blob/master/connection_diagrams/later_component.svg)
* [First component in the circuit, LED connected](https://github.com/biomakespace/OpenPlantToy/blob/master/connection_diagrams/first_component_with_led.svg)
* [Not the first component in the circuit, no LED connected](https://github.com/biomakespace/OpenPlantToy/blob/master/connection_diagrams/later_component_with_led.svg)

All connection diagrams are based on this [generic diagram of an Arduino Nano, with pin numberings](https://github.com/biomakespace/OpenPlantToy/blob/master/connection_diagrams/nano_diagram.svg).