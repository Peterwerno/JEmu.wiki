# Assemblers and debuggers

Every processor in JEmu comes with an assembler, a disassembler and a debugger. The windows use them directly – *File → Open* takes `.asm` sources, assembles them and starts the program; Cmd/Ctrl+R assembles again after a change in an external editor – and all of them also run from the command line (`java -cp jemu.jar <class> …`).

## The tools

| Processor | Assembler | Disassembler | Command line |
|---|---|---|---|
| Z80 | `z80.tools.Z80Asm` | `z80.tools.Z80Disasm` | `Z80Asm [--spectrum\|--zx81\|--cpm\|--sms] src.asm [out.bin\|out.hex\|out.com] [-l out.lst]` |
| Intel 8080 | `i8080.tools.I8080Asm` | `i8080.tools.I8080Disasm` | `I8080Asm src.asm [out.bin\|out.hex\|out.com] [-l out.lst]` |
| MOS 6502/6510/2A03 | `mos6502.tools.M6502Asm` | in `mos6502.M6502Opcodes` | `M6502Asm src.asm [out.prg\|out.ptp\|out.bin\|out.nes] [-l out.lst] [--c64\|--kim1\|--nes]` |
| Motorola 6809 | `m6809.tools.M6809Asm` | `m6809.tools.M6809Disasm` | `M6809Asm [--vectrex] src.asm [out.bin\|out.hex] [-l out.lst]` |
| Intel 4004 | `i4004.tools.I4004Asm` | `i4004.tools.I4004Disasm` | `I4004Asm [-o out.bin] [-l out.lst] src.asm` |
| UC-2000 CPU | `uc2000.tools.UC2000Asm` | `uc2000.tools.UC2000Disasm` | `UC2000Asm [-o out.bin] [-l out.lst] src.asm` |

The machine options (`--c64`, `--spectrum`, …) make the names of that machine's ROM routines and registers known, so a program can `CALL PR_STRING` or `JSR CHROUT`.

**Syntax.** Each assembler speaks the usual syntax of its processor's manufacturer: Zilog for the Z80 (`LD A,(IX+5)`, `DEFB`, `DEFM`), Intel / CP/M ASM for the 8080 and the 4004 (`MVI A,0FFH`, `DB`, `DW`), Motorola for the 6809 (`LDA #$12`, `FCB`, `FCC`, `SETDP`), and the common 6502 style (`LDA #$12`, `.byte`, `.text`, local `@labels`, `.basic` for a C64 start line). The UC-2000 assembler follows azya52's axasm and produces byte-identical output. The disassemblers write the same syntax, so their output assembles back to the same bytes – the tests check this for every opcode.

**Shared engine.** The 8080, Z80 and 6809 assemblers are thin subclasses of `org.jemu.micro.asm.Assembler`: two passes, labels, `EQU`/`SET`/`=`, `ORG`, data directives, expressions with the usual operators, errors sorted by line, Intel HEX and listings. A subclass says which words are mnemonics and encodes one instruction; the Z80's instruction table is even generated from its disassembler. A new processor should use the engine too. The result (`AsmResult`) carries the bytes, the start address and the labels – `getAddressLabels()` (without constants) is what the debugger shows.

## Symbol files

Names for ROM routines, system variables and hardware registers live in plain text files on the class path:

```
# comment
FFD2 CHROUT ; output a character (KERNAL)
D020 BORDER ; border colour
```

They are in `src/main/resources/z80/` (`spectrum48`, `zx81`, `cpm`, `sms`), `mos6502/` (`c64`, `kim1`, `nes`), `m6809/` (`vectrex`), plus `uc2000-firmware.sym` and `busicom-141pf.sym` at the top of the resources. `debug.SymbolTable` reads them; `SymbolTable.over(parent)` layers the labels of the assembled program over the machine's names (the program's own names win).

## Debuggers

`debug.ui.CpuDebuggerWindow` serves the Z80, 8080 and 6809 machines (Spectrum, ZX81, CP/M, Altair, Master System, Vectrex). The 6502 machines (C64, KIM-1, NES) have `mos6502.ui.M6502DebuggerWindow`, the UC-2000 and the Busicom their own windows from earlier. All of them offer:

* the code around the PC with labels, bytes, instruction and notes from the symbol file, undocumented opcodes marked;
* breakpoints (click in the first column or F9), F5 run/stop, F7 step, F8 step over, Shift+F8 step out, F4 run to the selected line;
* registers and flags (editable while stopped), the stack with return addresses, memory as hex (editable);
* the state of the machine's chips (`debugState()`): video position and registers, sound channels, timers, mapper, drive …;
* a line assembler under the code: type an instruction, Enter writes it and moves on.

Cmd/Ctrl+D opens the debugger, Cmd/Ctrl+B stops the machine where it is and opens it.
