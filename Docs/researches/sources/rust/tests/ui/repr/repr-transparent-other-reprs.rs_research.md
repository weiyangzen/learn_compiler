# Research: sources/rust/tests/ui/repr/repr-transparent-other-reprs.rs

## Purpose
This negative UI test covers representation attribute checking for `repr transparent other reprs`. It verifies which `repr(...)` forms are accepted on structs, enums, unions, functions, packed/aligned items, transparent wrappers, and related diagnostic paths.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `TransparentPlusC`, const/static `u8`, struct `TransparentPlusPacked`, struct `TransparentPlusAlign`, struct `SeparateAttributes`, fn `main`. Main semantic features: array repeat expressions, representation attributes. The source is small and purpose-built: 18 physical lines, 13 nonblank lines, 5 attribute/directive-style Rust attribute lines, and 4 inline diagnostic marker lines. Representative code fragments: `#[repr(transparent, C)]`; `struct TransparentPlusC {`; `ptr: *const u8`; `}`; `#[repr(transparent, packed)]`; `struct TransparentPlusPacked(*const u8);`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/repr` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/repr/repr-transparent-other-reprs.rs`.

## Risks
Risk is in layout validation order and attribute gating; representation checks can be preempted by earlier errors, so changes may move diagnostics or accept unsupported layout combinations. The file has 1 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: #[repr(transparent, C)] //~ ERROR cannot have other repr; #[repr(transparent, packed)] //~ ERROR cannot have other repr; #[repr(transparent, align(2))] //~ ERROR cannot have other repr; #[repr(transparent)] //~ ERROR cannot have other repr; #[repr(C)]. Expected diagnostics include: `ERROR cannot have other repr`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
