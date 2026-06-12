# Research: sources/newlib-cygwin/libgloss/xstormy16/crtn.s

## Purpose

`crtn.s` closes the Xstormy16 `.init` and `.fini` sections by emitting `ret` instructions.

## Important APIs/Data Structures

- Emits `ret` in `.init`.
- Emits `ret` in `.fini`.
- Pairs with `crti.s`.

## Control Flow

When linked after other init/fini fragments, these returns terminate the functions begun by `crti.s`.

## Dependencies

It depends on linker object ordering after constructor/destructor section contributors.

## Integration Points

`Makefile.inc` installs `crtn.o` with the startup object set.

## Risks

If omitted or ordered incorrectly, `_init` or `_fini` can fall through into unrelated code.

## Test/Build Signals

Build/runtime signals are clean calls to `_init` and `_fini` without fall-through.
