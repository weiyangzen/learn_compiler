# Research: sources/sparse/compile.h

## Purpose

`compile.h` declares the minimal backend interface used by `compile.c`. It isolates the compile driver from the concrete i386 emission implementation.

## Important APIs/Data Structures

- Forward declaration: `struct symbol`.
- `emit_one_symbol(struct symbol *)` emits one expanded symbol.
- `emit_unit_begin(const char *)` starts per-translation-unit output.
- `emit_unit_end(void)` finishes per-translation-unit output.

## Control Flow

There is no runtime control flow in this header. It establishes the call order expected by the driver: begin a unit, emit symbols, then end the unit.

## Dependencies

The header depends only on the existence of `struct symbol`. It does not include parser or symbol headers, keeping the contract small.

## Integration Points

`compile.c` includes this header and calls all three functions. `compile-i386.c` includes it and provides the definitions. Any alternate backend can replace `compile-i386.c` if it implements the same functions.

## Risks

The interface does not express ownership, error reporting, target selection, or backend capabilities. It also assumes a single global emission stream and does not pass context objects, which matches the current backend but limits reuse.

## Test/Build Signals

The primary signal is compile/link success between `compile.c` and exactly one backend implementation. Header compatibility tests are simple: include `compile.h` from a C file with only an opaque `struct symbol *` and verify it compiles.
