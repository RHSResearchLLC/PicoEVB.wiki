Install the PicoEVB into any available, compatible M.2 or mPCIe slot. 

Note: If installing into an mPCIe slot, make sure the slot is mPCIe and not mSATA. PicoEVB cannot be used in a mSATA slot. For motherboards that have dual-purpose mPCIe/mSATA slots, make sure the BIOS is set for mPCIe.

PicoEVB comes pre-loaded with PCIe capable firmware. After installing, boot up the computer. If you can observe the LEDs, LEDs B & C (top corner of the board), and LED 'A' should be blinking (indicating the PCIe clock is active.

On Linux, type
    `lspci | grep Xilinx`

and you should see `Serial controller: Xilinx Corporation Device 7021`