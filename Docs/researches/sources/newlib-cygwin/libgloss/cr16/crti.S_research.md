# Research: sources/newlib-cygwin/libgloss/cr16/crti.S

## Purpose

`crti.S` supplies the opening prologues for the CR16 `.init` and `.fini` sections. It is linked before compiler runtime objects so that constructor and destructor section fragments form callable `_init` and `_fini` functions.

## Important APIs and Data Structures

- Defines `_init` in the `.init` section.
- Defines `_fini` in the `.fini` section.
- Uses the CR16 `push ra` instruction to save the return address at the start of both functions.
- Emits object identity metadata through `.file` and `.ident`.

## Control Flow

There is no standalone runtime loop. When `_init` or `_fini` is called, control first enters the prologue emitted here, saving `ra`. The linker places later `.init` or `.fini` fragments after this prologue, and `crtn.S` supplies the matching epilogue.

## Dependencies

This file depends on the linker preserving `.init` and `.fini` section order and on the assembler supporting CR16 syntax. Correct behavior also depends on `crtn.o` being linked after all other init/fini contributors.

## Integration Points

`crt1.S` calls `__init` and registers `__fini`; this file contributes the low-level section prologue behind those runtime hooks. `Makefile.inc` builds and installs it as `crti.o`, which the toolchain startup sequence must place before `crtbegin.o` and other contributors.

## Risks

If link order is wrong, `.init` and `.fini` may miss either the prologue or epilogue and corrupt return flow. The file names `_init` and `_fini`, while `crt1.S` references `__init` and `__fini`; target ABI aliases or linker behavior must reconcile those symbols. Any ABI change to return-address handling requires matching updates here and in `crtn.S`.

## Test and Build Signals

Signals include successful assembly, `crti.o` preceding other init/fini fragments in link lines, constructors executing without return-address corruption, and destructors returning cleanly through the `crtn.S` epilogue.
