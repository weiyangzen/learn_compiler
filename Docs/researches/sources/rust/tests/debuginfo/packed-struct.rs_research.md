# Research: sources/rust/tests/debuginfo/packed-struct.rs

## Purpose
This file is a focused Rust compiler test fixture for debug information coverage for `packed-struct` type layout and value rendering. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: layout (64 bit): aaaa bbbb bbbb bbbb bb.. .... cccc cccc dddd dddd dddd dd.. | layout (64 bit): xx.. yyyy zz.. .... wwww wwww | layout (64 bit): aabb bbbb bbbb bbbb bbbb bbbb bbcc cccc cccc cccc cccc cccc ccdd dddd dd.

## Important APIs/Data Structures
structs: `Packed`, `PackedInPacked`, `PackedInUnpacked`, `Unpacked`, `UnpackedInPacked`; functions: `main`, `zzz`.
Key attributes include `#![allow(unused_variables)]`, `#[repr(packed)]`.

## Control Flow
The test builds a small program with `main`, initializes representative values, then reaches the debugger breakpoint via `zzz()`. Harness directives run 14 debugger commands and compare printed values or locations against annotations.

## Dependencies
harness flags `compile-flags:-g`.

## Integration Points
debugger test harness (GDB, LLDB); source breakpoint comments such as `#break`.

## Risks
platform/debugger-specific output can differ, as shown by ignore directives; layout-sensitive or unsafe constructs make debugger rendering brittle.

## Test/Build Signals
Harness directives/signals: `compile-flags:-g`, `disable-gdb-pretty-printers`, `ignore-backends: gcc`, `gdb-command:run`, `gdb-command:print packed`, `gdb-check:$1 = packed_struct::Packed {x: 123, y: 234, z: 345}`, `gdb-command:print packedInPacked`, `gdb-check:$2 = packed_struct::PackedInPacked {a: 1111, b: packed_struct::Packed {x: 2222, y: 3333, z: 4444}, c: 5555, d: packed_struct::Packed {x: 6666, y: 7777, z: 8888}}`, `gdb-command:print packedInUnpacked`, `gdb-check:$3 = packed_struct::PackedInUnpacked {a: -1111, b: packed_struct::Packed {x: -2222, y: -3333, z: -4444}, c: -5555, d: packed_struct::Packed {x: -6666, y: -7777, z: -8888}}`, plus 19 more directives.
Expected validation signals include 7 `gdb-command` entries; 6 `gdb-check` expectations; 7 `lldb-command` entries; 6 `lldb-check` expectations; `compile-flags:-g`; `ignore-backends: gcc`.
