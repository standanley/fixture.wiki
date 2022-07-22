# Install
See instructions on the readme [here](https://github.com/standanley/fixture#installation)

# Set up circuit for testing

First, you need a netlist for the circuit you plan to characterize. The first step is to create a circuit schematic that includes the typical load for the circuit. For an amplifier, you might create a new schematic that has an instance of the amp you want, plus a capacitor/resistor network attached to the output, and then input/output pins connected to the input/outputs you want to model. Typically, this “wrapped” version would have the same exact pinout as the instance, and the only difference is the extra load on the output. 

Next, set up an ADEL window for that schematic (which includes an instance of the circuit plus load). This is where you include any global variable values. You MUST also set the model libraries under setup -> model libraries.  It’s also best to turn off saved nodes with Results -> save all... -> check “None” for “Select Signals to Save” (the tool will manually add the necessary saves; you can add more saves here if you plan to manually debug the waveforms, but the psf file size will grow and the python library can’t handle that very well). Then export the netlist with simulation -> netlist -> create. Make a note of the location of the exported netlist; you will need it for the config file (you can also move it somewhere convenient, but then you will have to move it again every time you modify the circuit). 

# Set up config file

You must create a configuration file that is specific to the circuit you want to model. See detailed instructions about the config file [here](https://github.com/standanley/fixture/wiki/Config-File).

# Other peripheral files

# Running