# Research: sources/rust/tests/debuginfo/pretty-std-collections-hash.rs

## Purpose
This file is a focused Rust compiler test fixture for debugger pretty-printing coverage for `pretty-std-collections-hash` values. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: CDB doesn't like how libstd.natvis casts to tuples before this version. | https://github.com/rust-lang/rust/issues/76352#issuecomment-687640746 | cdb-only | HashSet.

## Important APIs/Data Structures
functions: `main`, `zzz`.
Key attributes include `#![allow(unused_variables)]`.

## Control Flow
The test builds a small program with `main`, initializes representative values, then reaches the debugger breakpoint via `zzz()`. Harness directives run 32 debugger commands and compare printed values or locations against annotations.

## Dependencies
imports `use std::collections::HashSet`, `use std::collections::HashMap`; harness flags `compile-flags:-g`; uses standard library collections/sync/runtime types.

## Integration Points
debugger test harness (CDB); source breakpoint comments such as `#break`.

## Risks
pretty-printer behavior may change independently of Rust semantics.

## Test/Build Signals
Harness directives/signals: `min-cdb-version: 10.0.18362.1`, `compile-flags:-g`, `cdb-command: g`, `cdb-command: dx hash_set,d`, `cdb-check:hash_set,d [...] : { len=15 } [Type: [...]::HashSet<u64,[...]>]`, `cdb-check:    [len]            : 15 [Type: [...]]`, `cdb-check:    [capacity]       : [...]`, `cdb-check:    [[...]] [...]    : 0 [Type: u64]`, `cdb-command: dx hash_set,d`, `cdb-check:    [[...]] [...]    : 1 [Type: u64]`, plus 60 more directives.
Expected validation signals include 32 `cdb-command` entries; 36 `cdb-check` expectations; `compile-flags:-g`; `min-cdb-version: 10.0.18362.1`.
