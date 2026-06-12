# Research: sources/newlib-cygwin/include/gdb/signals.def

## Purpose
Defines the canonical GDB target signal list and remote-protocol numbering through `SET(symbol, constant, name, string)` macro entries. It is data for generating enums and string/name tables.

## Important APIs/Data Structures
Entries cover traditional Unix signals, realtime signal ranges, Solaris/internal signals, unknown/default markers, Mach exceptions, and `GDB_SIGNAL_LAST`. `GDB_SIGNAL_FIRST` is defined at signal zero. Each entry carries an enum symbol, stable integer value, protocol name, and display description.

## Control Flow
The file is included by code that defines `SET`. Inclusion expands the signal table into an enum, mapping arrays, or conversion logic depending on the include context.

## Dependencies
Requires a defining macro `SET`. It is paired with `gdb/signals.h` for enum generation.

## Integration Points
Used by GDB core signal handling, remote protocol translation, target wait/status reporting, and user-facing signal name/string conversion.

## Risks
Signal numbering is externally visible in remote protocols and must not be disturbed. New signals must be appended before `GDB_SIGNAL_LAST` and added unconditionally, not behind platform conditionals.

## Test/Build Signals
Signals include enum/table generation builds, remote protocol signal conversion tests, string/name lookup tests, and compatibility tests ensuring existing numeric assignments remain unchanged.
