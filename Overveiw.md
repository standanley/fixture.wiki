This wiki is a quick guide to getting started with Fixture, but if you have further questions you can also consult the examples and adapt them to your needs. If you are still stuck, email the developer at Daniel+fixture@Stanley5.com.

In order to run Fixture for circuit analysis you will need a spice circuit to simulate, a simulator configuration file, and a circuit configuration file.

## spice Circuit to Simulate

TODO image

Generally, as a user you will already have the circuit you want to simulate. Often, you do not need to make any changes. Here are a few cases where you may want to consider modifying the circuit before running Fixture:
- Adding a load. Fixture will not add any explicit load to the output of your circuit (unless you specify a capacitive load in the Simulator Configuration File). We encourage users to add a realistic load (possibly the next stage of the circuit) in the spice file directly. If the load may change depending on inputs to a different part of the circuit, those inputs and their effects can also be added to the circuit being modeled.
- Process variation. If you want to model process variation you can run Fixture multiple times with different spice files corresponding to different corners or Monte Carlo variations. You can also add additional input pins that control variation of specific components (e.g. an input that maps to a voltage-controlled resistor, to emulate a resistor that varies due to process variation). 



## Simulator Configuration File
TODO

## Circuit Configuration File

This is the file where you guide Fixture to properly exercise your circuit and create a model that will suit your specific needs. There are a lot of options, so the file has its own wiki page here (TODO).