Vivado doesn't automatically recognize the JTAG cable built into the PicoEVB. Vivado will connect to the PicoEVB using Vivado's "virtual cable driver". To make this work, a simple tcp/ip server needs to be running on the same computer where PicoEVB is installed.

See <https://github.com/RHSResearchLLC/xvcd> for details on how to build and use the virtual cable driver