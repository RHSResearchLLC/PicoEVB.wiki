Vivado doesn't automatically recognize the JTAG cable built into the NanoEVB. Vivado will connect to the NanoEVB using Vivado's "virtual cable driver". To make this work, a simple tcp/ip server needs to be running on the same computer where NanoEVB is installed.

See <https://github.com/RHSResearchLLC/xvcd>