# Research: sources/rust/tests/ui/repr/repr-c-int-dead-variants.rs

## Purpose
This negative UI test covers representation attribute checking for `repr c int dead variants`. It verifies which `repr(...)` forms are accepted on structs, enums, unions, functions, packed/aligned items, transparent wrappers, and related diagnostic paths.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: enum `Void`, enum `UnivariantU8`, enum `TwoVariantsU8`, struct `Align8U64`, enum `DeadBranchHasOtherFieldU8`, fn `main`. Main semantic features: array repeat expressions, representation attributes. The source is small and purpose-built: 39 physical lines, 31 nonblank lines, 9 attribute/directive-style Rust attribute lines, and 3 inline diagnostic marker lines. Representative code fragments: `#![feature(rustc_attrs)]`; `#![allow(dead_code)]`; `enum Void {}`; `#[repr(C, u8)]`; `#[rustc_dump_layout(debug)]`; `enum UnivariantU8 {`.

## Control Flow
The file uses `main` as the primary test entry point. Looping code is present, so borrow scopes or name lookup are tested across repeated control-flow edges. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/repr` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/repr/repr-c-int-dead-variants.rs`.

## Risks
Risk is in layout validation order and attribute gating; representation checks can be preempted by earlier errors, so changes may move diagnostics or accept unsupported layout combinations. The file has 1 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: #![feature(rustc_attrs)]; #![allow(dead_code)]; @ normalize-stderr: "pref: Align\([1-8] bytes\)" -> "pref: $$SOME_ALIGN"; @ normalize-stderr: "randomization_seed: \d+" -> "randomization_seed: $$SEED"; #[repr(C, u8)]; #[repr(C, align(8))]. Expected diagnostics include: `ERROR layout_of`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
