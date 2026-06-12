# Research: sources/newlib-cygwin/libgloss/arc64/crtn.S

## Purpose

`crtn.S` supplies the closing epilogue fragments for ARC64 `.init` and `.fini` sections.

## Important APIs and Data Structures

The file emits `POPR blink` and `j_s [blink]` in both `.init` and `.fini`, using `asm.h` macros.

## Control Flow

The linker places this object last in each section. After all init or fini body fragments execute, these instructions restore the saved link register and return to the caller.

## Dependencies

It depends on `asm.h` and correct link ordering after `crti.o` and all section contributors.

## Integration Points

This file completes the constructor/destructor section control flow started by `crti.S` and invoked by `crt0.S`.

## Risks

Wrong link order causes early return or stack imbalance in init/fini processing.

## Test and Build Signals

Build signals are installed `crtn.o`. Runtime signals include `_init` and `_fini` returning cleanly without corrupting `blink`.
