# Research: sources/valgrind/coregrind/m_gdbserver/gdb/signals.h

## Purpose

`gdb/signals.h` defines GDB remote-protocol target signal numbers used by Valgrind's embedded gdbserver. The enum preserves GDB's stable signal numbering so Valgrind can translate host signals to protocol values without changing wire compatibility.

## Important APIs/Data Structures

- `enum target_signal` enumerates `TARGET_SIGNAL_0` through `TARGET_SIGNAL_LAST`.
- Values cover traditional Unix signals, realtime ranges, Solaris and IRIX variants, Mach exceptions, `TARGET_SIGNAL_INFO`, `TARGET_SIGNAL_UNKNOWN`, and `TARGET_SIGNAL_DEFAULT`.
- `TARGET_SIGNAL_LAST` is a sizing sentinel used for arrays such as `pass_signals`.

## Control Flow

This header has no runtime control flow. Other gdbserver code indexes, compares, and translates these enum values when building stop replies, passing signal policy, and reporting signal names.

## Dependencies

The file is self-contained apart from normal C enum support. Translation helpers are implemented elsewhere, notably in the gdbserver signal mapping code and callers in `server.c` and `m_gdbserver.c`.

## Integration Points

`server.c` allocates `pass_signals[TARGET_SIGNAL_LAST]`, handles `QPassSignals`, and emits resume replies using target signal numbers. `m_gdbserver.c` uses `target_signal_from_host`, `target_signal_to_host`, and `target_signal_to_name` to coordinate Valgrind host signal handling with GDB's protocol.

## Risks

The comments warn that existing numeric assignments must not be disturbed because the values are part of the remote protocol. Adding conditional or reordered entries would break compatibility with GDB and existing stubs. Array users also depend on `TARGET_SIGNAL_LAST` staying beyond all valid enum values.

## Test/Build Signals

Build signals are successful compilation of all gdbserver files using the enum. Runtime signals include correct stop-reply signal bytes, correct `QPassSignals` behavior, and no out-of-bounds access for unknown or realtime signal translations.
