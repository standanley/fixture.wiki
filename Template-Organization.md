Each type of circuit we can handle has its own template entry in [fixture/templates](https://github.com/standanley/fixture/tree/master/fixture/templates). Different things we might want to measure about the circuit are organized into individual `Test`s. 

# Template
### required_ports
These are the ports that every instance of this circuit type must have. Think input and output to an amplifier, clock on a sampler, etc. The user will be asked to assign these names to specific pins in their circuit instance. In some cases they may be "vectored", for example, to map an amplifier's main and calibration inputs, or to make a signal differential.

### required_info
Any additional information that the user must provide in order to use this template. For example, in an amplifier, the user must provide the approximate time it takes for the output to settle so that the tool can make a reasonable testbench.

### Individual tests
Each of these is a subclass of `TemplateMaster.Test`, and is discussed in more detail in a later section on this page.

### tests_all
Just a list of every Test subclass defined for this template. If I knew how to detect them automatically, I would.

### tests
List of tests to run as default if the user doesn't specify a list in the config.

# Test

### parameter_algebra
This is the basic relationship between inputs and outputs that will be used to model the circuit.  

### num_samples
How many datapoints to collect for this sample. This is absolutely the wrong place to define this because it should depend on the number of coefficients, etc. but this is how it's done for now. 

### vector_mapping
`Dict[str, List[str]]`
Each key is a thing from parameter_algebra. That thing should be vectored when things in its corresponding value are vectored. 

### out_vector
TODO honestly I can't remember what this is for off the top of my head, and I think its functionality has probably been replaced by vector_mapping

### input_domain
Function that determines the set of input dimensions for the test. Usually a very simple function, but sometimes involves some math to calculate input ranges.

### testbench
A [fault](https://github.com/leonardt/fault) testbench description of how to collect one datapoint for this test. 

### analysis
After running the simulation, how to get one datapoint from the testbench output. In many cases this is very simple because the read command was already specified in the `testbench` function, but in other cases it contains significant post-processing to get the datapoint from the raw simulation output.

### post_regression
Arbitrary processing of all the datapoints collected. Most templates don't use this.
