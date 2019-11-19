This is a high level overview of the whole system, from GUI to component hardware, explaining which connections and protocols are being used and where.

![High level connection diagram for the whole system, including the control computer/software](https://github.com/biomakespace/OpenPlantToy/blob/develop/Diagrams/High-Level-Connectivity.svg)

Here is a diagram that shows how the base station should be connected in the system.

[TODO]

For each component there are currently two possible configurations. 

With LED 

![Connectivity of a component with an LED](https://github.com/biomakespace/OpenPlantToy/blob/develop/Diagrams/LED.svg)

Without LED

![Connectivity of a component without an LED](https://github.com/biomakespace/OpenPlantToy/blob/develop/Diagrams/No-LED.svg)

The resistance of the current limiting resistor in the LED connections is not specified - be sure to use one suitable for the LED being used.

Connection diagrams are based on this [generic diagram of an Arduino Nano, with pin numberings](https://github.com/biomakespace/OpenPlantToy/blob/develop/Diagrams/Nano-Diagram.svg).