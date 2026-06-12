# Research: sources/rust/tests/ui/debuginfo/dwarf-versions.rs

## Purpose
This UI test validates accepted and rejected values for `-Cdwarf-version`. DWARF versions 2 through 5 must pass, while 0, 1, and 6 must report unsupported-version errors.

## Important APIs/Data Structures
The crate is `#![no_core]` and defines minimal lang items `PointeeSized`, `MetaSized`, and `Sized`, plus a `foo()` function.

## Control Flow
There is no runtime flow. Each revision recompiles the minimal cdylib with a different `-Cdwarf-version` value.

## Dependencies
It requires the x86 LLVM backend, targets `x86_64-unknown-linux-gnu`, emits debuginfo through `-g`, and uses unstable `no_core` lang items.

## Integration Points
The file integrates rustc codegen option validation, revision-specific UI testing, LLVM target availability, and no-core compilation.

## Risks
Future DWARF support policy changes would require updating both accepted revisions and diagnostics. Missing LLVM components can skip or fail the test outside the intended signal.

## Test/Build Signals
Revisions `two`, `three`, `four`, and `five` are `check-pass`; revisions `zero`, `one`, and `six` must emit unsupported DWARF version errors.
