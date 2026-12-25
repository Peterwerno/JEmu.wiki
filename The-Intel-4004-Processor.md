# The intel 4004 Processor
This processor is commonly seen as the first microprocessor. It is a 4 bit processor which means its registers are commonly 4 bits wide (with grouping 8 and 12 bits for larger data can be achieved).
Unfortunately, information is scarce, so I focused development around a few documents, such as:

http://bitsavers.trailing-edge.com/components/intel/MCS4/MCS-4_Assembly_Language_Programming_Manual_Dec73.pdf

http://datasheets.chipdb.org/Intel/MCS-4/datashts/intel-4004.pdf

For this processor, I had to add the generic bit size to allow 4-bit memory. Also, some of the concepts such as the RAM status flags need to be embedded into the system.


## Where it stands today

The first core turned out to mix up nibble and byte addresses; it was rewritten from the MCS-4 manual in 2026 (`org.jemu.micro.i4004`): all 46 instructions on byte addresses, the three-level stack, the TEST pin, and `MCS4` with the 4001 ROMs and their ports and the 4002 RAMs with their status characters and output ports.

It runs the **Busicom 141-PF**, the calculator the 4004 was made for, with its original program (from the [4004.com](https://www.4004.com) project): keyboard, lamps, switches and the drum printer, printing red and black – with the printer's sound. The 4004 has an assembler (`I4004Asm`, Intel mnemonics) and a disassembler (`I4004Disasm`) that turns the Busicom's ROM back into source that assembles to the same bytes; the Busicom's window has a debugger with names for the program's routines and two games of our own for the calculator (number guessing and Mastermind). More on [jemu.org/busicom](https://jemu.org/busicom/).
