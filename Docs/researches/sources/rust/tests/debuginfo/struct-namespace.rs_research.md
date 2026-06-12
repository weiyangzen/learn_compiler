# Research: sources/rust/tests/debuginfo/struct-namespace.rs

## Purpose
This file is a focused Rust compiler test fixture for debug information coverage for `struct-namespace` type layout and value rendering. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: Check that structs get placed in the correct namespace.

## Important APIs/Data Structures
structs: `Struct1`, `Struct2`, `Struct1`, `Struct2`; modules: `mod1`; functions: `main`, `zzz`.
Key attributes include `#![allow(unused_variables)]`, `#![allow(dead_code)]`.

## Control Flow
The test builds a small program with `main`, initializes representative values, then reaches the debugger breakpoint via `zzz()`. Harness directives run 5 debugger commands and compare printed values or locations against annotations.

## Dependencies
harness flags `compile-flags:-g`.

## Integration Points
debugger test harness (LLDB); source breakpoint comments such as `#break`.

## Risks
platform/debugger-specific output can differ, as shown by ignore directives.

## Test/Build Signals
Harness directives/signals: `ignore-gdb`, `compile-flags:-g`, `disable-gdb-pretty-printers`, `lldb-command:run`, `lldb-command:v struct1`, `lldb-check:(struct_namespace::Struct1)[...]`, `lldb-command:v struct2`, `lldb-check:(struct_namespace::Struct2)[...]`, `lldb-command:v mod1_struct1`, `lldb-check:(struct_namespace::mod1::Struct1)[...]`, plus 2 more directives.
Expected validation signals include 5 `lldb-command` entries; 4 `lldb-check` expectations; `compile-flags:-g`.
