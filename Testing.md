# Testing

```
mvn test
```

runs all unit tests (about 310; JUnit 5). They run headless – the machines are driven without any window.

## Tests that need ROMs

Tests for machines whose ROMs are not in the repository (UC-2000, ZX81, KIM-1, C64, 1541, Vectrex) look for the ROMs on the class path and **skip themselves** with `assumeTrue` when they are missing. On a fresh clone they are reported as skipped, not failed; put the ROMs into `src/main/resources` ([ROMs and licences](ROMs-and-Licences)) to run them. The Spectrum, Busicom, Altair, CP/M, Master System and all CPU tests need nothing.

## The CPU test suites

The processor cores are checked against public test suites. These are not in the repository (several are GPL, the 6502 single-step tests are over 1 GB); clone them next to JEmu and pass their location as a system property:

| Suite | Source | Property | Test class |
|---|---|---|---|
| ZEXDOC, ZEXALL (Z80) | [agn453/ZEXALL](https://github.com/agn453/ZEXALL) | `-Djemu.zex=../z80tests` | `Z80ZexTest` |
| TST8080, 8080PRE, CPUTEST, 8080EXM | [superzazu/8080](https://github.com/superzazu/8080) (`cpu_tests`) | `-Djemu.8080tests=../8080tests` | `I8080SuiteTest` |
| Klaus Dormann's functional test (6502) | [Klaus2m5/6502_65C02_functional_tests](https://github.com/Klaus2m5/6502_65C02_functional_tests) | `-Djemu.6502tests=../6502tests` | `MOS6502SuiteTest` |
| Tom Harte's single-step tests (6502) | [SingleStepTests/65x02](https://github.com/SingleStepTests/65x02) (`6502/v1`) | `-Djemu.harte=../65x02/6502/v1` | `MOS6502SuiteTest` |
| blargg's NES tests (CPU, PPU, APU, MMC3) | [christopherpow/nes-test-roms](https://github.com/christopherpow/nes-test-roms) | `-Djemu.nestests=../nes-test-roms` | `NesSuiteTest` |

```
mvn test -Djemu.zex=../z80tests -Djemu.8080tests=../8080tests \
         -Djemu.6502tests=../6502tests -Djemu.harte=../65x02/6502/v1 \
         -Djemu.nestests=../nes-test-roms
```

Without the properties these 9 tests are skipped. ZEXALL takes about a minute at full speed, 8080EXM about 40 seconds, the single-step tests about 40 seconds, the 19 NES test ROMs about 20 seconds. The NES tests report through memory: $6000 holds 0x80 while running and then the result (0 = passed), the text from $6004 says what failed.

The 6809 has no such suite; it was compared instruction by instruction with another emulator's core on random programs (registers, memory writes, cycles). That comparison code stays outside the repository, because the reference is GPL.

## Writing tests

* Test one chip on its own first (a register, an interrupt, a counter), then the machine with a small program assembled inside the test.
* Sound: render a tone and count zero crossings instead of comparing samples.
* Pictures: check pixels at known places (`getPicture()`), or the text on screen where the machine offers it (`getScreenText()` on the C64 and the Spectrum).
* Mind real-world start-up times: the C64 needs about 3 s of machine time to reach READY, the ZX81 3–4 s, the 128K Spectrum's 48 BASIC tests its RAM first – run enough frames before typing.
* `src/test/resources` holds golden files for the UC-2000 tests; when the test classes are run outside Maven, copy them along.
