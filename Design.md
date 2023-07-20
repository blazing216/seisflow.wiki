We see seismological data processing as a dataflow. A minimal dataflow comprises one or multiple sources, a series of processing (filters), and one output.

We define 'filter' as a coding unit that accepts one input and produces one output. A filter can have a few parameters that can be configured. In the implementation, a filter may corresponds to a function, with the first argument being the input, the rest of the arguments being parameters, and the return being the output.

Code generation may be needed for ??

A GUI application that can make the assembly of the dataflow easier.