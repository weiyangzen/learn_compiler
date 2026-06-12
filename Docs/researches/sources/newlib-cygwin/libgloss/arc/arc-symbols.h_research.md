# Research: sources/newlib-cygwin/libgloss/arc/arc-symbols.h

## Purpose

`arc-symbols.h` maps generic startup and heap symbol names to compiler-specific linker symbols for ARC runtimes.

## Important APIs and Data Structures

Important macros are `STACK_TOP`, `SMALL_DATA_BASE`, `SMALL_DATA_BSS_START`, `SMALL_DATA_BSS_END`, `START_HEAP`, and `END_HEAP`. They expand to MetaWare symbols under `__CCAC__` and GNU linker symbols under `__GNUC__`.

## Control Flow

Startup assembly and `_sbrk` include this header and refer to the generic names. The preprocessor selects the correct symbol spelling for the active toolchain.

## Dependencies

It depends on linker scripts defining the selected symbols and on compiler predefined macros distinguishing MetaWare from GCC.

## Integration Points

This header ties ARC `crt0.S`, ARC64 startup, and heap growth code to board and simulator linker scripts.

## Risks

If linker scripts omit or rename any mapped symbols, startup or allocation fails at link time. The BSS end mapping differs by toolchain and must match memory layout expectations.

## Test and Build Signals

Build signals are resolved linker symbols for startup and `_sbrk`. Runtime signals include correct stack placement, BSS clearing range, and heap bounds.
