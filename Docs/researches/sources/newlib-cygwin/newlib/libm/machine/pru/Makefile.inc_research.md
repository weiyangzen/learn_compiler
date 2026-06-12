# Research: sources/newlib-cygwin/newlib/libm/machine/pru/Makefile.inc

## Purpose

This automake fragment adds PRU ABI classification wrappers to Newlib `libm.a`.

## Important APIs/Data Structures

- `%C%_src` lists `fpclassify`, `isfinite`, `isinf`, `isnan`, and `isnormal` wrappers for double and float.
- `libm_a_SOURCES += $(%C%_src)` appends them to the archive.

## Control Flow

Automake expands the PRU machine directory and compiles each small wrapper as part of the libm archive.

## Dependencies

It depends on Newlib's automake machinery and PRU ABI expectations for externally visible classification helper names.

## Integration Points

The wrappers satisfy TI CLPRU ABI symbols while delegating classification semantics to Newlib/compiler builtins.

## Risks

Dropping a wrapper can break links with TI-built objects even though GCC itself might inline equivalent operations. Adding non-ABI names would bloat the archive without benefit.

## Test/Build Signals

Build signals include all ten wrapper objects in PRU libm and successful linking against TI CLPRU object files that reference these names.
