# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/functional_record_update_on_non_struct.rs

## Purpose
This handler reports functional record update syntax (`..base`) when used with a target that is not a struct.

## Important APIs/Data Structures
`functional_record_update_on_non_struct` maps `hir::FunctionalRecordUpdateOnNonStruct` to stable rustc hard error `E0436`.

## Control Flow
The handler creates a diagnostic at `d.base_expr` with the fixed message `functional record update syntax requires a struct`.

## Dependencies
It depends on crate diagnostic helpers and the HIR diagnostic payload.

## Integration Points
HIR identifies invalid record update targets, such as enum variants; this handler provides the user-facing range and error code.

## Risks
The diagnostic points at the base expression, so range clarity depends on HIR preserving the base expression pointer.

## Test/Build Signals
Tests cover an enum variant record update as an error and a normal struct update as accepted.
