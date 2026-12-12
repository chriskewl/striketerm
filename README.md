# StrikeTerm 2014 — Archive

This repository is the **archive of StrikeTerm 2014** for the Commodore 64.
It is kept as it was; no new feature work happens here. Development of the
new, larger and faster **C64 Ultimate** version continues in its own project,
built on this code.

More about Chris Kewl's projects: https://chriskewl.com

## What's here

| File | What it is |
|---|---|
| `novaterm/nt10r2.d64` | Novaterm 10r2 (disk image dated 29 November 2001), the last Novaterm: its own TCP/IP stack (SLIP, PPP, DNS), telnet, a shell, e-mail and the terminal, as separate modules |
| `st2013final.d64` | Striketerm 2013, the earlier release (disk name `BUGFIXED 03/13`). Its 65 modules are byte-for-byte the same as 2014's; it differs in the main program (`STRIKETERM2013`), a `STRIKEDATA` config file with its phone book, and three small test capture files |
| `st2014final.d64` | **The full final release.** Boot it with `LOAD"STRIKETERM 2014",8` then `RUN` |
| `st2014-tester.d64` | The earlier tester disk: `ST2014` (uncompiled BASIC, 125 blocks) and `BLITZ COMPILER` |
| `st2014.bas` | The tester's `ST2014` as a plain-text listing (petcat format, 954 lines, lines 14–3826) |
| `Makefile` | Rebuilds `st2014.prg` and `st2014.d64` from `st2014.bas` |
| `LICENSE` | GNU GPL v3 |

The text listing matches the program on the tester disk line for line. The
final release's main program is the Blitz!-compiled build, so the listing is
the closest source on hand for it, not an exact match.

## The final release disk

Disk name `STRIKETERM 2014`, ID `ST`, 66 files:

- **Main program:** `STRIKETERM 2014` (Blitz!-compiled, 104 blocks)
- **Core machine language:** `STRIKE1.ML`, `STRIKE2.ML`, `STRIKE-RTL.ML`
- **Terminal emulations (`TERM.`):** Standard, ANSI, ANSI-40col, VT102, VT52,
  with matching `ASC.` translation tables
- **Fonts (`FONT.`, `FONT80.`, `FONT81.`):** NovaTerm, Nova Wide, ANSI,
  ANSI Wide, ANSI-40col, VT102+52, VT Wide
- **File transfer protocols (`PRT.`):** ZModem, YModem Batch, YModem-G,
  XModem-CRC, XModem-1K, XModem-1K-G, Punter, Multi-Punter, Kermit,
  WXModem Recv
- **Modem:** Hayes Fast
- **RAM expansion (`RAM.`):** Internal, Alt-Internal, VDC+Internal,
  VDC+Alt-Int, REU, BBG-GeoRAM, RAMLink, RAMDrive; plus `REU-RETROSURF`
- **80-column drivers (`80COL.`):** Default, Fast-REU, VDC (25, 28, 43 and
  50 lines)
- **Serial drivers (`SERIAL.`):** WinVICE, SwiftLink, Turbo232, Swift-DF,
  Swift-D7, T232-DF, HART, Comet, User Port, UP9600, RetroSurf
- **Clock (`TIME.`):** Manual, CMD Drive, CMD Mouse, BBRTC Port 1,
  BBRTC Port 2

## Building

Needs `petcat` and `c1541` from the [VICE](https://vice-emu.sourceforge.io/) emulator.

```
make
```

This writes `st2014.prg` and a fresh `st2014.d64`.

## Notes

- At startup the program loads `strike1.ml` and `strike2.ml` from the boot
  drive. They aren't on the tester disk, so to run a build made from
  `st2014.bas`, copy them over from `st2014final.d64`.

## History

- **Novaterm** by Nick Rossi (1989-1997; last version 9.6c), one of the best
  known C64 terminal programs. Version 10 took it onto the Internet, with a
  TCP/IP stack, telnet and e-mail on the C64 itself; Novaterm 10r2 was
  finished by Errol Smith with Nick Rossi's blessing (archived here in
  `novaterm/`).
- **Striketerm 2013** by Alwyz (of Afterlife, Scene World Magazine and
  Underground Domain Inc.), released 9 December 2012
  ([CSDb](https://csdb.dk/release/?id=113492)), also known as the
  "Novaterm 9.6c Hack": "a streamlined hack of Novaterm for the modern day
  C-64", compatible with Novaterm 9.6 modules.
- **Striketerm 2014** by Alwyz: the final version (both are archived here).
- **StrikeTerm Ultimate** by Chris Kewl: new code for the C64 Ultimate,
  using Striketerm 2014 as its spec
  ([chriskewl/striketerm-ultimate](https://github.com/chriskewl/striketerm-ultimate)).

Novaterm was sold commercially in the 1990s; Nick Rossi later made it free,
which is what made Striketerm possible. Free to use and share is not the
same as the GPL, though, so the GPL notice in this repository may not cover
the Novaterm code Striketerm is built on.

## Credits

- Text listing and Makefile: Daniel Schwen
  ([dschwen/striketerm](https://github.com/dschwen/striketerm)), merged here
  in December 2026.
