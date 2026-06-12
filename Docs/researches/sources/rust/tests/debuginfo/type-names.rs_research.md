# Research: sources/rust/tests/debuginfo/type-names.rs

## Purpose
This file is a focused Rust compiler test fixture for debuginfo regression coverage for `type-names`. It is intentionally small and uses compiletest directives or fixture bytes to exercise one compiler/debugger behavior rather than application logic.
Source comments emphasize: GDB changed the way that it formatted Foreign types | STRUCTS | ENUMS | TUPLES.

## Important APIs/Data Structures
structs: `Struct1`, `GenericStruct`, `Struct2`, `Struct3`; enums: `Enum1`, `Enum2`, `Enum3`; type aliass: `ForeignType1`, `ForeignType2`, `AssocType`, `Output`, `AssocType`, `Output`; modules: `mod1`, `mod2`; traits: `Trait1`, `Trait2`, `Trait3`, `TraitNoGenericsButWithAssocType`; functions: `dummy`, `dummy`, `dummy`, `foo`, `foo`, `rust_fn`, `rust_fn_with_return_value`, `generic_function`, `printf`, `main`, `zzz`.
Key attributes include `#![allow(unused_variables)]`, `#![feature(extern_types)]`, `#[allow(improper_ctypes)]`.

## Control Flow
The test builds a small program with `main`, initializes representative values, then reaches the debugger breakpoint via `zzz()`. Harness directives run 67 debugger commands and compare printed values or locations against annotations.

## Dependencies
imports `use std::marker::PhantomData`, `use std::ptr`, `use self::Enum1::{Variant1, Variant2}`, `use self::Enum3::{Variant1, Variant2}`; harness flags `compile-flags:-g`; uses standard library collections/sync/runtime types.

## Integration Points
debugger test harness (GDB, CDB); source breakpoint comments such as `#break`.

## Risks
platform/debugger-specific output can differ, as shown by ignore directives; layout-sensitive or unsafe constructs make debugger rendering brittle.

## Test/Build Signals
Harness directives/signals: `ignore-lldb`, `ignore-aarch64-pc-windows-msvc: Arm64 Windows cdb doesn't support JavaScript extensions.`, `min-gdb-version: 9.2`, `compile-flags:-g`, `disable-gdb-pretty-printers`, `ignore-backends: gcc`, `gdb-command:run`, `gdb-command:whatis simple_struct`, `gdb-check:type = type_names::Struct1`, `gdb-command:whatis generic_struct1`, plus 165 more directives.
Expected validation signals include 50 `gdb-command` entries; 49 `gdb-check` expectations; 17 `cdb-command` entries; 53 `cdb-check` expectations; `compile-flags:-g`; `ignore-backends: gcc`.
