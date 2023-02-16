# Update to the config file
I decided that we need it to be easier to have fine-grained control over what the tool does. From now on the config file will be longer and more explicit. I also think I will not go with "smart defaults", rather, the tool will complain if the config doesn't spell out what it's supposed to do. We can make the config less annoying by 1) introducing some shorthand ways to do common things, and 2) putting the smart defaults into the interactive config generator.

## Header stuff
TODO

## physical_pinout
This section must match exactly the physical pins that the circuit has. This is where we define bus sizes, pin directions (only in and out supported for now), and electrical type (voltage vs. current).

## proxy_signals
This is where we give names to any conceptual signals that are not already physical pins. Differential and common mode signals are defined here. Quantities that are derived from an output pin, such as the width of a pulse are defined here (unless they are already part of a template, e.g. the oscillator template knows how to derive a frequency from the output). 

## template_pins
Here, the template pins are matched up to physical pins or proxy signals. They can also be matched up to a list of signals to vector the input/output.

## stimulus_generation
This section lists all the information about the inputs to be passed to the circuit. For physical inputs or proxy inputs, nominal values or acceptable ranges should be listed. This is also the place to define bus types for the purpose of stimulus generation. Also, you can create sample groups to simultaneously choose samples for multiple inputs that must follow some constraint.

TODO: maybe buses should always be defined as proxy signals?

## optional_signals
This is where you define expressions based on signals that will be used to model extracted parameters. If a parameter is linear with respect to a signal, then that signal can be used directly without being listed in the optional_signals section. But if an output parameter has any other relationship with respect to an input signal, that relationship should be defined here.

## optional effects
A simple list of which signals each parameter is modeled with respect to.

