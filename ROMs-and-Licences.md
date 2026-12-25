# ROMs and licences

JEmu itself is free software under the **LGPL 2.1**. The firmware of the machines mostly belongs to their makers and is not ours to give away; this page says what is in the repository and what users bring along.

## ROMs per machine

| Machine | Files | In the repository? | Where JEmu looks |
|---|---|---|---|
| Seiko UC-2000 | `UC2000.rom` (6 KB) | no – Seiko/Epson | class path `/UC2000.rom`, else asks once; comes with azya52's Emulator2000 (`assets/`) |
| Busicom 141-PF | `busicom-141pf.bin` (1280 B) | **yes** – the binary from the 4004.com project is freely distributable | class path |
| Sinclair ZX81 | `zx81.edition1.rom` … `edition3.rom` | no | `src/main/resources/`, else asks |
| ZX Spectrum 48K / 128K | `zxspectrum/spectrum48.bin`, `spectrum128-0.bin`, `spectrum128-1.bin` | **yes** – Amstrad allows redistribution (see `zxspectrum/README.txt`, the notice has to stay with them) | class path |
| MOS KIM-1 | `kim1/6530-002.bin`, `6530-003.bin` | no | `src/main/resources/kim1/` (ignored by Git), else asks |
| Commodore 64 | `c64/basic.901226-01.bin`, `kernal.901227-03.bin`, `characters.901225-01.bin`; 1541: `c64/1541.rom` | no – Cloanto | `src/main/resources/c64/` (ignored by Git), else a chosen folder |
| Vectrex | `vectrex/system.rom` (8 KB) | no – free for non-commercial use only | `src/main/resources/vectrex/` (ignored by Git), else asks |
| Altair 8800, CP/M machine, Master System, NES | – | nothing needed (the consoles start the cartridge directly) | – |

The ROMs that may not be distributed are listed in `.gitignore`, excluded from the jar by the Maven profile `release`, and `packaging/package.sh` refuses to package if one slips through. Commercial games, cartridges and disks are never added either – not to the repository and not as screenshots on the website.

## Code and test data from elsewhere

* **No GPL code in JEmu.** Emulators and test suites under the GPL (vecx, reSID, ZEXALL, Klaus Dormann's tests, hoglet67's 6809 decoder …) may be read, and run locally for comparison, but nothing is copied into the repository. Where JEmu needed the same knowledge – the SID's combined waveforms, say – it has its own model.
* **Test suites stay outside** and are passed in with system properties ([Testing](Testing)) – also the NES test ROMs, whose licence is not stated.
* Sources under permissive licences are credited where they are used: the UC-2000 core is a port of azya52's Emulator2000 (CC0); the 6502 single-step tests are MIT.
* **Example programs are our own** – code, fonts and graphics – so they can go into the repository and onto the website.
