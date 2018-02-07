Vivado doesn't automatically recognize the JTAG cable built into the PicoEVB. Vivado will connect to the PicoEVB using Vivado's "virtual cable driver". To make this work, a simple tcp/ip server needs to be running on the same computer where PicoEVB is installed.

See the links below for setting up the cable driver daemon.

[Linux instructions](https://github.com/RHSResearchLLC/xvcd/tree/master/linux)

[Windows instructions](https://github.com/RHSResearchLLC/xvcd/tree/master/win)

