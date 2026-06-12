# Research: sources/newlib-cygwin/libgloss/m68k/atari/atari-crtn.S

## Purpose

Provides the Atari `.fini` epilogue that terminates the TOS process after destructors have run.

## Important APIs and Data Structures

Exports `_fini` and `_program_return_code`. Uses GEMDOS Pterm (`trap #1` function `0x4c`) with the stored program return code.

## Control Flow

The `.init` fragment is empty. In `.fini`, after crtend/global destructors, it pushes `_program_return_code`, pushes function `0x4c`, and invokes trap #1. A BSS word stores the code.

## Dependencies

Depends on `atari-crt0.S` or `_exit` setting `_program_return_code` and on GEMDOS trap #1 termination semantics.

## Integration Points

Installed as Atari `crtn.o`, this is the final runtime fragment paired with `atari-crti.o` and `atari-crt0.o`.

## Risks

If `.fini` ordering is wrong, destructors may not run before Pterm. The return code storage is 16-bit, so wider status values are truncated.

## Test and Build Signals

Signals include final process termination through GEMDOS and correct propagation of the low-word return code after `exit`/destructor processing.
