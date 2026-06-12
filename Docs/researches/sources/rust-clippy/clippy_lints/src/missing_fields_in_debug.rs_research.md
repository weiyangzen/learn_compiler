# Research: sources/rust-clippy/clippy_lints/src/missing_fields_in_debug.rs

## Purpose
Implements `MISSING_FIELDS_IN_DEBUG`, a pedantic lint for manual `Debug` implementations of structs that use `Formatter::debug_struct` but omit one or more fields without calling `finish_non_exhaustive`.

## Important APIs/Data Structures
Helpers include `should_lint`, `as_field_call`, `check_struct`, and `report_lints`. The lint tracks field names through an `FxHashSet<Symbol>` gathered from direct `self.field` accesses and `.field("name", ...)` debug builder calls.

## Control Flow
`check_item` filters to non-derived, non-expanded `impl Debug for X` where `X` resolves to a struct/enum/union and finds the `fmt` body. It obtains type checking for that body, requires `debug_struct` usage and no `finish_non_exhaustive`, then only proceeds for actual structs. `check_struct` scans the body for direct accesses and debug field calls, ignores `PhantomData` fields, and reports missing field spans when at least one direct self-field access was present.

## Dependencies
The lint uses rustc HIR item and impl metadata, diagnostic items for `Debug`, `Formatter`, and `DebugStruct`, body-specific typeck results, Clippy expression traversal, and language item detection for `PhantomData`.

## Integration Points
It is registered by `declare_lint_pass!(MissingFieldsInDebug => [MISSING_FIELDS_IN_DEBUG])`. It integrates with the `core::fmt` builder API rather than trying to parse arbitrary formatting macros.

## Risks
It deliberately misses `write!`-based implementations and helper function calls to reduce false positives. It ignores tuple structs and enums. Field-name strings in `.field` are trusted, so incorrect strings can affect detection.

## Test/Build Signals
Tests should cover missing fields, all fields present, `finish_non_exhaustive`, `PhantomData`, derived Debug, tuple structs, enums, `write!` implementations, helper methods, and direct self-field access gating.
