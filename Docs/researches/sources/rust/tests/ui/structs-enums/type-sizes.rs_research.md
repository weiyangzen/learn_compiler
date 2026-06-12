# Research: sources/rust/tests/ui/structs-enums/type-sizes.rs

## Purpose

`sources/rust/tests/ui/structs-enums/type-sizes.rs` is a Rust UI-test source file for struct and enum language behavior. It acts as a run-pass execution test, directives: run-pass, needs-deterministic-layouts, key declarations include struct t, enum e1, fn main and keeps the compiler behavior around `type-sizes.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `t`, `u`, `v`, `v2`, `w`, `x`, `y`, `ReorderedStruct`, `BoolInTheMiddle`, `Reorder4`, `Reorder2`, `ReorderWithNiche`, `EndNiche8`, `MiddleNiche4`, `ReorderEndNiche`, `RawVecDummy`, `... (2 more)`
- Enum declarations: `e1`, `e2`, `e3`, `ReorderedEnum`, `ReorderedEnum2`, `EnumEmpty`, `EnumSingle1`, `EnumSingle2`, `EnumSingle3`, `EnumSingle4`, `EnumSingle5`, `EnumWithMaybeUninhabitedVariant`, `NicheFilledEnumWithAbsentVariant`, `Option2`, `CanBeNicheFilledButShouldnt`, `AlwaysTaggedBecauseItHasNoNiche`, `... (7 more)`
- Fn declarations: `main`
- Imported or linked items: `use std::mem::size_of`, `use std::num::NonZero`, `use std::ptr`, `use std::ptr::NonNull`, `use std::borrow::Cow`
- Exercised APIs and mechanisms: runtime equality assertions, runtime assertions, representation attributes.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values.

## Dependencies

- Crate attributes: `#![allow(non_camel_case_types)]`, `#![allow(dead_code)]`, `#![feature(never_type)]`, `#![feature(pointer_is_aligned_to)]`, `#![feature(rustc_attrs)]`
- Source-level dependencies: `use std::mem::size_of`, `use std::num::NonZero`, `use std::ptr`, `use std::ptr::NonNull`, `use std::borrow::Cow`

## Integration Points

- Located under `tests/ui/structs-enums`, so it is consumed by rustc compiletest as part of the UI suite for struct and enum language behavior.
- Passing behavior is validated by compiletest through the directive-selected mode rather than by external unit-test discovery.

## Risks

- Layout-sensitive checks can regress on representation, padding, niche optimization, or target alignment assumptions.

## Test and Build Signals

- Compiletest directives: run-pass, needs-deterministic-layouts
- Expected mode: run-pass execution test.
- Runtime signal comes from successful execution of `main` and its `assert!` or `assert_eq!` checks.
