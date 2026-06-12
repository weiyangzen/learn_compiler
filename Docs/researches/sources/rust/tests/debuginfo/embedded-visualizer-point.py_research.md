# Research: sources/rust/tests/debuginfo/embedded-visualizer-point.py

## Purpose
This Python helper is part of the debuginfo visualizer tests. It defines debugger-side pretty-printer logic for embedded debugger visualizer registration and formatting, so the Rust-side test can verify that embedded scripts are discovered and applied by GDB.

## Important APIs/Data Structures
- Classes: `PointPrinter`
- Functions: `lookup`
- Imports: `gdb`
- Debugger type tags handled: `embedded_visualizer::point::Point`

## Control Flow
GDB imports the script, constructs printer objects from `lookup` when a value tag matches, and calls `to_string` to render the debuggee value. State is captured from the incoming `gdb.Value` fields before formatting.

## Dependencies
The file depends on GDB's Python API, especially `gdb.current_objfile().pretty_printers`, `gdb.Value` field access, and Rust type tags emitted by the companion debuginfo test.

## Integration Points
It integrates with the Rust debuginfo test harness through the embedded visualizer mechanism and with GDB through the objfile pretty-printer registry. The companion Rust file provides the data shape that this printer expects.

## Risks
Type-tag spelling, field names, and GDB Python API availability are the sensitive points. A Rust layout/name change or debugger-side tag change can make the lookup silently return `None`, turning the test into a raw-value rendering path.

## Test/Build Signals
Build/test signal is the companion debuginfo test reaching GDB, loading this script, and observing the expected pretty-printed value. A direct Python syntax check is also useful because import-time errors would prevent registration.
