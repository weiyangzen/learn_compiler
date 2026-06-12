# Research: sources/rust/tests/ui/repr/repr-c-dead-variants.rs

## Purpose
This negative UI test covers representation attribute checking for `repr c dead variants`. It verifies which `repr(...)` forms are accepted on structs, enums, unions, functions, packed/aligned items, transparent wrappers, and related diagnostic paths.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: enum `Void`, enum `Univariant`, enum `TwoVariants`, struct `Align8U64`, enum `DeadBranchHasOtherField`. Main semantic features: associated types/projections, array repeat expressions, representation attributes, name resolution and imports. The source is small and purpose-built: 66 physical lines, 54 nonblank lines, 12 attribute/directive-style Rust attribute lines, and 3 inline diagnostic marker lines. Representative code fragments: `#![feature(no_core, rustc_attrs)]`; `#![allow(dead_code)]`; `#![crate_type = "lib"]`; `#![no_std]`; `#![no_core]`; `extern crate minicore;`.

## Control Flow
Looping code is present, so borrow scopes or name lookup are tested across repeated control-flow edges. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `extern crate minicore`, `use minicore::*`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/repr` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/repr/repr-c-dead-variants.rs`.

## Risks
Risk is in layout validation order and attribute gating; representation checks can be preempted by earlier errors, so changes may move diagnostics or accept unsupported layout combinations. The file has 1 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: #![feature(no_core, rustc_attrs)]; #![allow(dead_code)]; #![no_std]; @ add-minicore; @ normalize-stderr: "pref: Align\([1-8] bytes\)" -> "pref: $$SOME_ALIGN"; @ normalize-stderr: "randomization_seed: \d+" -> "randomization_seed: $$SEED"; @ revisions: aarch64-unknown-linux-gnu; @[aarch64-unknown-linux-gnu] compile-flags: --target aarch64-unknown-linux-gnu. Expected diagnostics include: `ERROR layout_of`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
