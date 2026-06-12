# Research: sources/newlib-cygwin/libgloss/arc64/crti.S

## Purpose

`crti.S` supplies the opening prologue fragments for ARC64 `.init` and `.fini` sections.

## Important APIs and Data Structures

Important symbols are `_init` and `_fini`. It emits an initial pointer-sized zero word and pushes `blink` in each section using `PUSHR` from `asm.h`.

## Control Flow

The linker places this object before other init/fini fragments. Control enters `_init` or `_fini`, saves the return address, then falls through to subsequently linked section contents.

## Dependencies

It depends on `asm.h` for width-sensitive directives and push instructions.

## Integration Points

This file works with `crtn.S`, startup calls to `_init`, and `atexit(_fini)` to support constructors and destructors.

## Risks

Link order is critical: `crti.o` must come before section body objects and `crtn.o` after them. The leading zero word must be acceptable for the target ABI.

## Test and Build Signals

Build signals are installed `crti.o` and resolved `_init`/`_fini`. Runtime signals include init/fini returning through the matching epilogue.
