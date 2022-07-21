In this file, users give information about their circuit to help the tool create a testbench. It's typically named something like `my_amplifier_config.yaml`. The path to this file will be given to the tool when it runs.


# name
The name of the user's circuit instance. Must match the spice/verilog module name.


# filepath
Location of the netlist/verilog file. Can be absolute or relative to the config file.

# template
Which template to use. The list of available templates can be found [here](https://github.com/standanley/fixture/blob/qualcomm_changes/fixture/templates/__init__.py)

# checkpoint_controller
Information on which tests to run and which portions of each test to run. If this section is left out of the config, the default will be used. 
The default for the amplifier template runs the DCTest and DynamicTFTest, with all portions of the tests enabled:
```checkpoint_controller:
    DCTest:
        choose_inputs: True
        run_sim: True
        run_analysis: True
        run_post_process: True
        run_regression: True
    DynamicTFTest:
        choose_inputs: True
        run_sim: True
        run_analysis: True
        run_post_process: True
        run_regression: True
```
If you know your amplifier has no significant dynamic effects, you can skip the DynamicTFTest like so:
```checkpoint_controller:
    DCTest:
        choose_inputs: True
        run_sim: True
        run_analysis: True
        run_post_process: True
        run_regression: True
```
If you would like to skip choosing inputs, for example because you added sample points to `input_vectors.csv` by hand, you can change the corresponding line to False like so:
```checkpoint_controller:
    DCTest:
        choose_inputs: False
        run_sim: True
        run_analysis: True
        run_post_process: True
        run_regression: True
```

# pin
Here, the user enters information about each input and output to the circuit. This is generally the longest section of the config file. The best way to understand the format is to look at examples or use the interactive config generator. Here are the meanings of the different keywords:

### name
This must correspond exactly with the name in the circuit to be modeled. Buses can be represented with angle or square brackets, with the range inclusive, for example `my_bus[2:0]` (3 bits), `adj<7:0>` (8 bits), or `ctrl<0:3>` (4 bits). 

### direction
states whether this is an `input` or `output`. inout is not supported because the models are always feed-forward; in some cases you can model feedback with an extra port such as an input port for "resistive load". 

### value & nominal
These specify the acceptable input values for this pin. There are 4 possibilities for specifying input ranges:

1. A single, fixed value
`value: 900e-3`
The tool will always hold this input to this value, and will not characterize the tool with respect to this input. A common usage is to specify vdd if the user is not interested in characterizing with vdd variation.

2. A range of input values
`value: (0.4, 0.8)`
The tool will sweep the input over this range. This is the most common option, used for an amplifier's input range, a bias adjustment's input range, etc. When used for a digital bus, the endpoints are inclusive.

3. A range and a nominal value
`value: (0, 255)`
`nominal: 128`
The range behaves like in option 2, and nominal is the expected or intended value - for now this has no effect on the way the tool models, but is used for plotting effects of some inputs while other inputs are being held constant. If no nominal is specified, the tool will just assume it's the center of the input range.

4. Omitting this line (in the interactive config, leaving all 3 boxes blank)
` `
This option is only valid if the range is effectively given later in the `proxy_signals` section. Common usage is to omit the ranges for the positive/negative components to a differential input, because the actual ranges are defined by differential/common mode ranges in the proxy_signal section. 

### required/optional
This option currently appears only in the interactive config, to narrow down the datatype choices. In the actual config file, it is inferred from the datatype. A required pin is anything that corresponds to one of the explicitly required inputs or outputs for a particular template.

Required examples: Amplifier input, Amplifier output, PhaseBlender phaseA, PhaseBlender phaseB, Sampler input, Sampler clock

Optional examples: vdd input, current bias input, digital adjustment bus input, internal bias check output 

### datatype
Required input: `bit` or `real`. Simply corresponds to digital and analog inputs. The high/low values for digital inputs/outputs are specified in the test_config file.

Optional input: `analog`, `quantized_analog`, or `true_digital`. TODO link to another wiki page with more info about this. Optional inputs with continuously-ranged values are analog. Optional inputs 

Output: `bit` or `real`. The same options as required inputs.


### bus_type
`binary`: binary-weighted. Assigns a weight to each bit. `param = A*bus[0] + B*bus[1] + C*bus[2] + D.`

`signed_magnitude`: binary but with a sign bit. Effectively assigns a weight to each bit when the sign is low, and then a different weight to each bit when the sign is high. TODO this should allow for another line in the config for `sign_bit` to convey whether the highest or lowest order bit is the sign ... but I think it's not implemented yet and for now always assumes the high-order is the sign.

`thermometer`: thermometer coded. Assigns a weight to each bit, but will only apply inputs that are valid thermometer codes.

`one_hot`: one-hot encoding scheme. Assigns a weight to each bit, but will only assign one high at a time.

`binary_exact`: binary-weighted. Rather than assigning a weight for each bit, it assumes that the binary weighting is perfect and assigns a single weight for the slope. `param = A*(1*bit[0] + 2*bit[1] + 4*bit[2]) + B`. This is not recommended because it can hide bugs that would be exposed with 'binary', but this option might be necessary in cases where there is very little data, e.g. creating a model from the spec.

# proxy_signals
This section is the place to define signals that are conceptually important but don't correspond to physical pins (inputs/outputs) on the circuit. The most common use is to define differential/common mode signals. There are several `style`s of proxy signals:

### Linear combination
Define a signal that is a linear combination of other signals. This is how a differential / common mode signal is built.

`value`: exactly the same as the value keyword in the "pins" section.

`components`: signals which we are building a linear combination of.

`coefficients`: weights for each of the components. 

Examples:
```
indiff:
    style: linear_combination_in
    value: (-0.15, 0.15)
    components: [inp, inn]
    coefficients: [1, -1]
```
```
outcm:
    style: linear_combination_out
    components: [outp, outn]
    coefficients: [0.5, 0.5]
```

### Pulse Width - work in progress
The aim is to have an output signal which is the time between the last rising edge and falling edge. I believe this currently works for characterizing the circuit, but the tool cannot create verilog models with this functionality.

Example:
```
out_0_proxy:
    style: pulse_width
    reference: out<0>
```

### Vector
Pack multiple values into a single vector. Right now this has a very specific purpose, which is to "vector" the required inputs and outputs to a template. TODO write up a longer wiki page on what exactly that means. The most common use is to turn a template input/output differential.

`components`: The individual signals to pack into the vector.

Example:
```
input_test:
    style: vector
    components: [indiff, incm]
```




# template_pins
Each template will have a few required pins. This section tells the tool which user circuit pins correspond to those required pins. 

# extras
This section collects information specific to the template. For example, the amplifier Template asks for `approx_settling_time`. The Sampler template has an option to specify clock timing information in this section.

# test_config_file
A pointer to another file which has information about interacting with the simulator. Typically you can use one simulator information file for all your circuits.

# mgenero
A pointer to a another file that has the information needed to run mGenero to produce a verilog model of the tool. Theoretically this mgenero_config file should not depend on the user circuit, but it's still a work in progress right now.
