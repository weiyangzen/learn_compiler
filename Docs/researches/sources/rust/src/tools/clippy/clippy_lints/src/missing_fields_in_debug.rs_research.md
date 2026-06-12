# Research: sources/rust/src/tools/clippy/clippy_lints/src/missing_fields_in_debug.rs

## Purpose
Implements `MISSING_FIELDS_IN_DEBUG`, warning when a manual `Debug` implementation for a struct uses `Formatter::debug_struct` but omits struct fields without calling `finish_non_exhaustive`.

## Important APIs/Data Structures
Helpers include `should_lint`, `as_field_call`, `check_struct`, and `report_lints`. `FxHashSet<Symbol>` records field names discovered through direct `self.field` access or `.field("name", ...)` debug-builder calls.

## Control Flow
`check_item` filters to non-derived, non-expanded `impl Debug for Struct`. It finds the `fmt` body and typeck results, verifies the body uses `debug_struct` and not `finish_non_exhaustive`, then compares struct fields against observed field uses. Missing non-`PhantomData` fields produce notes.

## Dependencies
Uses HIR impl/type paths, associated item lookup, typeck body results, diagnostic item names, expression visitors, `VariantData`, and source spans.

## Integration Points
Registered as a late item lint with `declare_lint_pass!`; integrates with rustc's diagnostic items for `Debug`, `Formatter`, and `DebugStruct`.

## Risks
It intentionally ignores write-style Debug impls, tuple structs, and enums. It does not follow helper function calls, so complex but complete implementations may false-positive or avoid linting depending on direct field access.

## Test/Build Signals
Tests should cover complete and incomplete debug_struct impls, `finish_non_exhaustive`, derived Debug, tuple structs, enums, PhantomData fields, helper functions, direct field access without `.field`, and macro-generated impls.
