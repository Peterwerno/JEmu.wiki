# The Seiko UC 2000 Wrist Watch Computer

This watch actually set off the idea for the emulator project. After obtaining one of these odd watches in early 2021, I have been trying to find information on the watch for quite some time.
A lot of support came from Azya52 who coded a tetris game for this watch which you can find here:
https://github.com/azya52/seiko

Also, this website offered some information:
http://www.sigma957.org/ 
which unfortunately has been taken offline now.

Lots of useful information also here: https://sudonull.com/post/66861-Reverse-engineering-of-the-first-Seiko-UC-2000-smart-watch#google_vignette

Here is some early screenshot of the emulator for the UC 2000:
![UC 2000 emulator screenshot](https://user-images.githubusercontent.com/90000748/134238359-8537e12d-7e7c-46ea-983f-5519b39deb67.png)

## Where it stands today

The watch runs its **original firmware** in JEmu, instruction by instruction. The core (`org.jemu.micro.uc2000`) is a port of azya52's [Emulator2000](https://github.com/azya52/Emulator2000) (CC0) and was checked against it; the window shows the watch with its greenish LCD and the four buttons SET, MODE, TRANSMIT and SELECT. The firmware itself is not part of JEmu – JEmu asks for `UC2000.rom` (6 KB) the first time ([ROMs and licences](ROMs-and-Licences)).

* **Tools:** `UC2000Asm`, an assembler that produces the same bytes as azya52's axasm, and `UC2000Disasm`; the debugger shows the firmware with names from our own symbol file `uc2000-firmware.sym` (no firmware code in it).
* **Nineteen games** of our own in `apps/` – Space Invaders, Vier gewinnt, Minensuche, Reversi, Snake, Backgammon, Breakout, Kniffel, Türme von Hanoi and more. The Maven build assembles them; the watch's window loads them like the original transmitter. Screenshots and downloads are on [jemu.org/uc2000](https://jemu.org/uc2000/).
* **Writing apps:** the firmware calls an app through a jump table at 0xC00 (start, every second, the buttons); an app that runs its own loop has to keep the clock going itself. The games' sources show how it's done.
