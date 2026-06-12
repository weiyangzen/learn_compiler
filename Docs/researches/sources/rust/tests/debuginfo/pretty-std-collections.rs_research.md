# Research: sources/rust/tests/debuginfo/pretty-std-collections.rs

## Purpose
This file is a focused Rust compiler test fixture for debugger pretty-printing coverage for `pretty-std-collections` values. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: (abbreviated because both values vary wildly over gdb versions and/or linux distributions) | (abbreviated because it's boring but we need enough elements to include internal nodes) | BTreeSet | BTreeMap.

## Important APIs/Data Structures
structs: `MyLeafNode`, `SimpleHasher`; functions: `finish`, `write`, `write_u64`, `main`, `zzz`.
Key attributes include `#![allow(unused_variables)]`, `#[derive(Default)]`.

## Control Flow
The test builds a small program with `main`, initializes representative values, then reaches the debugger breakpoint via `zzz()`. Harness directives run 19 debugger commands and compare printed values or locations against annotations.

## Dependencies
imports `use std::collections::BTreeMap`, `use std::collections::BTreeSet`, `use std::collections::HashMap`, `use std::collections::HashSet`, `use std::collections::VecDeque`, `use std::hash::{BuildHasherDefault, Hasher}`; harness flags `compile-flags:-g`; uses standard library collections/sync/runtime types.

## Integration Points
debugger test harness (GDB, LLDB); source breakpoint comments such as `#break`.

## Risks
platform/debugger-specific output can differ, as shown by ignore directives; pretty-printer behavior may change independently of Rust semantics.

## Test/Build Signals
Harness directives/signals: `ignore-android: FIXME(#10381)`, `ignore-windows-gnu: #128981`, `compile-flags:-g`, `ignore-backends: gcc`, `gdb-command: run`, `gdb-command: print btree_set`, `gdb-check:$1 = BTreeSet(size=15) = {0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14}`, `gdb-command: print empty_btree_set`, `gdb-check:$2 = BTreeSet(size=0)`, `gdb-command: print btree_map`, plus 30 more directives.
Expected validation signals include 14 `gdb-command` entries; 13 `gdb-check` expectations; 5 `lldb-command` entries; 4 `lldb-check` expectations; `compile-flags:-g`; `ignore-backends: gcc`.
