# Architecture

## Packages

Everything lives under `org.jemu`. `org.jemu.JEmu` is the start window; `org.jemu.micro` holds the shared base and one package per processor and per machine:

| Kind | Packages |
|---|---|
| Processors | `z80`, `i8080`, `mos6502`, `m6809`, `i4004`, `uc2000` |
| Tools per processor | `*.tools` – assembler, disassembler, the `CpuView` for the debugger |
| Shared chips | `via` (6522 VIA), `ay` (AY-3-8912) |
| Shared infrastructure | `asm` (assembler engine), `debug` (debugger, symbol tables, debugger window) |
| Machines | `uc2000`, `busicom`, `altair`, `zx81`, `spectrum`, `kim1`, `c64`, `c1541`, `vectrex`, `sms`, `nes`, `z80.cpm` – each with a `ui` subpackage for its window |

The README has a table of the classes in each package.

## CPU cores and buses

A CPU core knows nothing about the machine it is in. It talks to a **bus interface** that the machine implements:

```java
public interface Z80Bus {
    int read(int address);
    void write(int address, int value);
    default int fetchOpcode(int address) { return read(address); }   // M1 cycle, e.g. for the ZX81's video
    default int in(int port) { return 0xFF; }
    default void out(int port, int value) { }
    default void interruptAcknowledged() { }
}
```

`I8080Bus`, `M6502Bus` and `M6809Bus` look alike (the 8080 adds stack accesses for the Altair's status lamps, the 6809 an `idle()` cycle). Interrupts go the other way: the machine sets lines on the core (`setIntLine`, `nmi`, `setIntData` for the Z80's interrupt bus value).

There are two ways the timing works:

* **Per instruction** – the Z80, the 8080, the 4004 and the UC-2000 CPU execute one instruction and return how many clock cycles it took (`runNextOpCode()`); the machine then advances its other chips by that many cycles. Where the exact moment inside an instruction matters (the Spectrum's contended memory, the ZX81's video), the machine works it out from the core's cycle counter.
* **Per bus cycle** – the 6502 and the 6809 make exactly one bus call per clock cycle (dummy reads and idle cycles included). The machine clocks its chips inside `read`/`write`, so the VIC-II can stall the 6510 in the middle of an instruction and the 6522 runs in step with the CPU. The NES goes furthest: each bus cycle is split around the access (two PPU dots before, one after), and the interrupt lines reach the CPU one cycle late, which is how the 6502 polls them before the last cycle of an instruction – enough for blargg's dot-exact vertical blank and NMI tests.

## Machines

A machine class owns the core, the memory and the chips and implements the bus. The ones written since 2026 follow the same pattern:

* `runFrame()` (or `run(cycles)`) – runs one video frame; it asks the debugger before every instruction (`debugger.check(pc)`) and returns early when it holds.
* `debugStep()` – one instruction for the debugger's single step.
* `peek`/`poke` – memory access **without side effects** (reading a status register in the debugger must not acknowledge an interrupt).
* `debugState()` – a text description of the chips (video, sound, timers, mapper …) for the debugger window.
* `getPicture()` – the last complete frame as `int[]` RGB; `readSamples(short[], max)` – sound at 44.1 kHz from a ring buffer.
* `reset()`, `powerOn()`, loading media (`insert`, `loadPrg`, tapes, disks, snapshots).

A machine runs headless – the tests drive it without any window.

## Windows

Each machine has a viewer in its `ui` package with a `main()` that `JEmu` starts by reflection. They share their layout:

* A **worker thread** runs the machine frame by frame (or in 10 ms slices) under `synchronized (machine)`, sleeps to keep real speed, or runs flat out in *Full speed*.
* A **Swing timer** (~16 ms) copies the picture into a `BufferedImage` and repaints; a status line shows speed and state.
* **Sound** goes to a Java Sound `SourceDataLine`; the worker writes only what `available()` allows, so it never blocks. Without a sound device JEmu stays silent.
* **Keys** come through a `KeyEventDispatcher` that only acts while the machine's window is active.
* Settings (speed, sound, ROM paths, last folder) are kept with `java.util.prefs.Preferences`.
* Menus follow the same order: *File* (open, Cmd/Ctrl+R assemble again, *Examples*, close), *Machine* (reset F12, pause F5, speed, sound), *Debug* (Cmd/Ctrl+D debugger, Cmd/Ctrl+B stop here), *Help*.

## Debugger

`debug.CpuDebugger` is processor-neutral: breakpoints, pause/resume, run to, step over (run to the instruction after the call) and step out (optionally with a test that recognises a return instruction). `debug.ui.CpuDebuggerWindow` shows code, registers, stack, memory and the machine's `debugState()`; it learns about the processor through a `CpuView` (`Z80View`, `I8080View`, `M6809View`) and about the machine through a small `Target` interface (`lock`, `debugger`, `peek`, `poke`, `step`, `cycles`, `state`). The 6502 machines, the UC-2000 and the Busicom have their own windows from before. See [Assemblers and debuggers](Assemblers-and-Debuggers).
