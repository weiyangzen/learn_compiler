# Research: sources/newlib-cygwin/libgloss/microblaze/_exception_handler.S

## Purpose
Default MicroBlaze software exception handler.

## Important APIs/Data Structures
Defines `_exception_handler`.

## Control Flow
Receives control from the software exception vector and performs the default action, typically returning or looping depending on the implementation.

## Dependencies
Depends on vector branches in CRT files and MicroBlaze exception ABI.

## Integration Points
Provides a default symbol that applications can override for software exceptions.

## Risks
Default handling is minimal and may not clear exception state. Production firmware should install a real handler.

## Test/Build Signals
CRT vector links should resolve `_exception_handler`; software exception injection should reach this symbol.
