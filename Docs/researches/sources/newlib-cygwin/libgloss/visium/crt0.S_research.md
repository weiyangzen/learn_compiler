# Research: sources/newlib-cygwin/libgloss/visium/crt0.S

## Purpose

This is Visium startup assembly. It initializes the stack and data/BSS areas, then transfers control into the C runtime and `main`.

## Important APIs/Data Structures

- Exported startup symbol: `__start`.
- Uses linker symbols for stack/data boundaries.
- Calls initialization paths before user `main` and termination paths after it returns.

## Control Flow

Control begins at `__start`, establishes the initial register/stack state, prepares memory sections, calls runtime initialization, invokes `main`, and exits through the linked `_exit` implementation.

## Dependencies

It depends on the Visium assembler, linker-provided section symbols, and the selected serial/hosted library symbols.

## Integration Points

`Makefile.inc` builds this as `crt0.o` for Visium multilib startup.

## Risks

Startup code is sensitive to linker-script symbol names and section placement. Any mismatch can leave BSS uncleared or stack invalid.

## Test/Build Signals

Build signals are successful assembly and links with each Visium archive. Runtime signals include zeroed globals and successful handoff to `main`.
