# Welcome to the JEmu wiki!

JEmu is an emulator suite for retro hardware, written in Java. Each machine is built from separate pieces – a CPU core, the chips around it, the memory map that connects them – and a window that shows it. The project started in 2021 with [the Seiko UC-2000 wrist watch computer](Seiko-UC-2000) and has grown into a collection of home computers, consoles and odd little machines, each with debuggers and assemblers for its processor.

**For users:** the website [jemu.org](https://jemu.org) has a page per machine with pictures, keys and downloads; ready-to-run builds are on the [releases page](https://github.com/Peterwerno/JEmu/releases/latest). **This wiki is for developers:** how the code is organised, how to build and test it, and how to add a machine.

## Machines

| Machine | Year | Processor | Package | Page |
|---|---|---|---|---|
| Seiko UC-2000 | 1984 | UC-2000 CPU (4 bit) | `org.jemu.micro.uc2000` | [uc2000](https://jemu.org/uc2000/) |
| Busicom 141-PF | 1971 | Intel 4004 | `org.jemu.micro.busicom` | [busicom](https://jemu.org/busicom/) |
| MITS Altair 8800 | 1975 | Intel 8080 | `org.jemu.micro.altair` | [altair](https://jemu.org/altair/) |
| Sinclair ZX81 | 1981 | Z80 | `org.jemu.micro.zx81` | [zx81](https://jemu.org/zx81/) |
| Sinclair ZX Spectrum 48K / 128K | 1982/1985 | Z80 | `org.jemu.micro.spectrum` | [spectrum](https://jemu.org/spectrum/) |
| MOS KIM-1 | 1976 | 6502 | `org.jemu.micro.kim1` | [kim1](https://jemu.org/kim1/) |
| Commodore 64 (+ 1541 drive) | 1982 | 6510 (+ 6502) | `org.jemu.micro.c64`, `c1541` | [c64](https://jemu.org/c64/) |
| Vectrex | 1982 | Motorola 6809 | `org.jemu.micro.vectrex` | [vectrex](https://jemu.org/vectrex/) |
| Sega Master System | 1986 | Z80 | `org.jemu.micro.sms` | [sms](https://jemu.org/sms/) |
| Nintendo Entertainment System | 1983/1985 | Ricoh 2A03 (6502) | `org.jemu.micro.nes` | [nes](https://jemu.org/nes/) |
| CP/M machine | – | Z80 | `org.jemu.micro.z80.cpm` | – |

All of them are started from the window `org.jemu.JEmu` (or directly: `JEmu c64`, `JEmu --list`).

## Processors

| Processor | Core | Checked with |
|---|---|---|
| Zilog Z80 | `z80.Z80` | ZEXDOC and ZEXALL |
| Intel 8080 | `i8080.I8080` | TST8080, 8080PRE, CPUTEST, 8080EXM |
| MOS 6502 / 6510 / 2A03 | `mos6502.MOS6502`, `MOS6510` | Klaus Dormann's functional test, Tom Harte's single-step tests (every bus cycle); as the NES's 2A03 blargg's CPU tests |
| Motorola 6809 | `m6809.M6809` | differential test against another emulator (~290 000 random instructions) |
| [Intel 4004](The-Intel-4004-Processor) | `i4004.Intel4004` | the Busicom's original program |
| [UC-2000 CPU](Seiko-UC-2000) | `uc2000.UC2000Cpu` | the watch's original firmware, compared with Emulator2000 |

## Pages

* [Building and running](Building-and-Running) – Maven, NetBeans, releases
* [Architecture](Architecture) – CPU cores, buses, machines, windows, timing
* [Adding a machine](Adding-a-Machine) – the checklist
* [Testing](Testing) – the unit tests and the external CPU test suites
* [Assemblers and debuggers](Assemblers-and-Debuggers) – the tools for each processor, symbol files
* [ROMs and licences](ROMs-and-Licences) – what may go into the repository and what not
* [The Seiko UC-2000](Seiko-UC-2000) and [the Intel 4004](The-Intel-4004-Processor) – how it started

## Still on the wish list

The Game Boy, the Atari 2600, pocket computers of the 80s (Sharp, Casio, Canon, Epson), the Apple II, a 68000 core with the Atari ST, the Macintosh and the Amiga, and the Triumph-Adler Alphatronic PC.
