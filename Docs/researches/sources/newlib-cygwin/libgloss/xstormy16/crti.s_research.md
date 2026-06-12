# Research: sources/newlib-cygwin/libgloss/xstormy16/crti.s

## Purpose

`crti.s` opens the Xstormy16 `.init` and `.fini` sections by defining `_init` and `_fini` labels.

## Important APIs/Data Structures

- Exports `_init` in `.init` and `_fini` in `.fini`.
- Does not emit returns; `crtn.s` supplies the closing `ret` instructions.

## Control Flow

The assembler places labels at the beginning of the init/fini sections so linked constructor/destructor fragments can be concatenated between this file and `crtn.s`.

## Dependencies

It depends on the linker ordering startup fragments before `crtn.o`.

## Integration Points

`Makefile.inc` installs `crti.o` as part of Xstormy16 startup support.

## Risks

Incorrect object ordering can leave `_init`/`_fini` without a proper return or with fragments in the wrong sequence.

## Test/Build Signals

Build signals are `_init` and `_fini` symbols in the final image and successful constructor/destructor calls from `crt0.s`.
