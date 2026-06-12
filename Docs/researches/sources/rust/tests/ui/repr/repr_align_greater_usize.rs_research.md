# Research: sources/rust/tests/ui/repr/repr_align_greater_usize.rs

## Purpose
This positive/auxiliary UI test covers representation attribute checking for `repr align greater usize`. It verifies which `repr(...)` forms are accepted on structs, enums, unions, functions, packed/aligned items, transparent wrappers, and related diagnostic paths.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `Kitten`, struct `Cat`, struct `BigCat`. Main semantic features: associated types/projections, array repeat expressions, representation attributes, name resolution and imports. The source is small and purpose-built: 27 physical lines, 21 nonblank lines, 6 attribute/directive-style Rust attribute lines, and 0 inline diagnostic marker lines. Representative code fragments: `#![feature(no_core)]`; `#![no_core]`; `#![crate_type = "lib"]`; `extern crate minicore;`; `use minicore::*;`; `#[repr(align(16384))]`.

## Control Flow
Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `extern crate minicore`, `use minicore::*`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/repr` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/repr/repr_align_greater_usize.rs`.

## Risks
Risk is in layout validation order and attribute gating; representation checks can be preempted by earlier errors, so changes may move diagnostics or accept unsupported layout combinations. There are no inline expected-error annotations, so the main risk is unintended failure of a pass/build/auxiliary case.

## Test/Build Signals
Harness directives/attributes: @ add-minicore; @ revisions: msp430 aarch32; @[msp430] needs-llvm-components: msp430; @[msp430] compile-flags: --target=msp430-none-elf; @[aarch32] build-pass; @[aarch32] needs-llvm-components: arm; @[aarch32] compile-flags: --target=thumbv7m-none-eabi; @ ignore-backends: gcc. No `//~` diagnostic annotations appear, indicating a pass-style or auxiliary source unless external harness metadata says otherwise. Pass/build markers in the source are the strongest success signal.
