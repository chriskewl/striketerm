# StrikeTerm 2014 — Archive

This repository is the **archive of StrikeTerm 2014** for the Commodore 64.
It is kept as it was; no new feature work happens here. Development of the
new, larger and faster **C64 Ultimate** version continues in its own project,
built on this code.

More about Chris Kewl's projects: https://chriskewl.com

## What's here

| File | What it is |
|---|---|
| `st2014-tester.d64` | The original tester disk image as uploaded: `ST2014` (tokenized BASIC, 125 blocks) and `BLITZ COMPILER` |
| `st2014.bas` | `ST2014` as a plain-text listing (petcat format, 954 lines, lines 14–3826) |
| `Makefile` | Rebuilds `st2014.prg` and `st2014.d64` from `st2014.bas` |
| `LICENSE` | GNU GPL v3 |

The text listing matches the program on the tester disk line for line.

## Building

Needs `petcat` and `c1541` from the [VICE](https://vice-emu.sourceforge.io/) emulator.

```
make
```

This writes `st2014.prg` and a fresh `st2014.d64`.

## Notes

- At startup `ST2014` loads two machine-language parts, `strike1.ml` and
  `strike2.ml`, from the boot drive. They are not on the tester disk and are
  not in this repository yet.

## Credits

- Text listing and Makefile: Daniel Schwen
  ([dschwen/striketerm](https://github.com/dschwen/striketerm)), merged here
  in December 2026.
