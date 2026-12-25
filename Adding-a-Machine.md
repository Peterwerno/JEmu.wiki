# Adding a machine

What a new machine needs, in the order it usually gets done. The Sega Master System (`org.jemu.micro.sms`) is a small, recent example to copy from.

## 1. The processor

If the core exists, the machine implements its bus interface. A new core goes into its own package with:

* the core itself, following the timing style of the others ([Architecture](Architecture)): exact cycle counts, interrupts, the undocumented behaviour real software relies on;
* a disassembler, an assembler on the shared engine `org.jemu.micro.asm.Assembler` and a `CpuView` for the debugger ([Assemblers and debuggers](Assemblers-and-Debuggers));
* tests – best against a public test suite or another emulator ([Testing](Testing)). Reference code under the GPL may be used *locally* for comparison, never copied into JEmu ([ROMs and licences](ROMs-and-Licences)).

## 2. The machine class

* memory map and mapper, the chips (shared ones: `via.VIA6522`, `ay.AY38912`), ports, keyboard or joypads;
* timing: clock, lines per frame, cycles per line, when interrupts come;
* `runFrame()` with `debugger.check(pc)` before each instruction, `debugStep()`, side-effect-free `peek`/`poke`, `debugState()`, `getPicture()`, `readSamples()`;
* loading media (cartridges, tapes, disks, snapshots) and, where the format allows, saving them again;
* a symbol file with the machine's addresses (`src/main/resources/<cpu>/<machine>.sym`, format `ADDR NAME ; note`) so the assembler and the debugger know the ROM routines and registers by name.

## 3. Tests

A JUnit test class in the same package: the chips on their own (video registers, interrupts, sound frequency by counting zero crossings, mapper, ports), then the machine running a program. Tests that need a ROM that is not in the repository skip themselves with `assumeTrue` when it's missing. Own test programs are written in the machine's assembler inside the test.

## 4. An example program of our own

Under `src/main/resources/<machine>-examples/`: a short program that shows what the machine can do (picture, sound, input) and that the window offers under *File → Examples*, assembled on the fly. It must be **our own** work – also its font or graphics – because it goes into the repository and onto the website. It should assemble with the machine's symbol file and, where the format has a header or checksum, produce an image that other emulators accept.

## 5. The window

A viewer in `<machine>.ui` with the usual menus and keys ([Architecture](Architecture)), the debugger (`CpuDebuggerWindow` with the core's `CpuView` and a `Target` for the machine), sound, full speed, the examples and *Save the source of …*. Check it by eye – the tests don't see what the window draws.

## 6. Making it known

* an entry in `JEmu.EMULATORS` (id, title, one-line description, viewer class) – entries whose class doesn't exist yet are shown greyed out;
* README: a section for the machine and a row in the package table;
* `packaging/release-notes.md`;
* if it needs a ROM that may not be distributed: `.gitignore`, the `release` profile in `pom.xml` and the check in `packaging/package.sh`;
* the website: a page `src/pages/<machine>.html` in the jemu.org repository (picture from the example program – no screenshots of commercial games), menu entry, tile and news on the start page, the page in `PAGES` of `deploy.sh`;
* this wiki: the tables on [Home](Home) and in [ROMs and licences](ROMs-and-Licences).
