# Research: sources/rust/tests/ui/repr/auxiliary/repr-transparent-non-exhaustive.rs

## Purpose
This positive/auxiliary UI test covers representation attribute checking for `repr transparent non exhaustive`. It verifies which `repr(...)` forms are accepted on structs, enums, unions, functions, packed/aligned items, transparent wrappers, and related diagnostic paths.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `Private`, struct `NonExhaustive`, enum `NonExhaustiveEnum`, enum `NonExhaustiveVariant`, struct `ExternalIndirection`. Main semantic features: associated types/projections, array repeat expressions. The source is small and purpose-built: 18 physical lines, 13 nonblank lines, 4 attribute/directive-style Rust attribute lines, and 0 inline diagnostic marker lines. Representative code fragments: `#![crate_type = "lib"]`; `pub struct Private { _priv: () }`; `#[non_exhaustive]`; `pub struct NonExhaustive {}`; `#[non_exhaustive]`; `pub enum NonExhaustiveEnum {}`.

## Control Flow
The test is mostly declaration-oriented; compiler behavior is triggered by parsing, type checking, resolving, or validating item definitions rather than by runtime execution. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/repr/auxiliary` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/repr/auxiliary/repr-transparent-non-exhaustive.rs`. Because it is under an `auxiliary` directory, it is likely compiled as support code for another listed UI test rather than as the main diagnostic fixture.

## Risks
Risk is in layout validation order and attribute gating; representation checks can be preempted by earlier errors, so changes may move diagnostics or accept unsupported layout combinations. There are no inline expected-error annotations, so the main risk is unintended failure of a pass/build/auxiliary case.

## Test/Build Signals
No special compile directives are visible; it relies on the default Rust UI test harness behavior for this file. No `//~` diagnostic annotations appear, indicating a pass-style or auxiliary source unless external harness metadata says otherwise. The build signal is successful compilation when used directly or as an auxiliary crate by another UI test.
