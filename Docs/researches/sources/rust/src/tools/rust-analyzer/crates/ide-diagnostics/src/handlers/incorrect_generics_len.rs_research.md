# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/incorrect_generics_len.rs

## Purpose
This handler reports the wrong number of lifetime, type, or const generic arguments.

## Important APIs/Data Structures
`incorrect_generics_len` consumes `hir::IncorrectGenericsLen`. The HIR payload supplies owner description, expected count, provided count, argument kind, and syntax pointer.

## Control Flow
The handler selects `lifetime` or `generic` wording from `IncorrectGenericsLenKind`, formats singular/plural grammar, and emits rustc hard error `E0107` at `d.generics_or_segment`.

## Dependencies
It depends on HIR's `IncorrectGenericsLenKind` and crate diagnostic helpers.

## Integration Points
This renderer is fed by type resolution/lowering and covers structs, enums, constants, associated types, and defaults.

## Risks
The handler has no fix, so users must infer whether to add or remove arguments. Correct treatment of defaults, elided lifetimes, generic associated types, and type aliases depends on HIR.

## Test/Build Signals
Tests cover partial generics, enum variants, lifetimes, elided lifetime behavior, type/const generics, defaults, constants, associated types, and several regressions around trait/type alias contexts.
