# Research: sources/rust-clippy/tests/ui/unnecessary_operation.rs

## Purpose

This UI test exercises `clippy::unnecessary_operation` for values, blocks, matches, and expressions that are evaluated for no useful effect while allowing cases with side effects.

## Important APIs/Data Structures

Primary lint surface: `clippy::deref_addrof`, `clippy::no_effect`, `clippy::uninlined_format_args`, `clippy::unnecessary_struct_initialization` and related diagnostics. Functions: `drop`, `drop`, `drop`, `get_number`, `get_struct`, `get_drop_struct`, `shl`, `main`, and 3 more. Structs: `Tuple`, `Struct`, `DropStruct`, `DropTuple`, `FooString`, `Cout`. Enums: `Enum`, `DropEnum`. Macros: `use_expr`. Imports and extern crates include `std::fmt::Display`, `std::ops::Shl`.

## Control Flow

`main` drives the primary positive and negative examples; macros `use_expr` create expansion-boundary cases; impl blocks check method, trait, and associated-item contexts. Expected diagnostics are encoded with 20 `//~` annotations.

## Dependencies

Code dependencies are local/std paths or listed extern crates: `std::fmt::Display`, `std::ops::Shl`.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unnecessary_operation.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

macro expansion and span ownership can change whether diagnostics are expected or rustfix-safe.

## Test/Build Signals

Important signals: 20 expected diagnostic annotations. Most common expected diagnostics: `unnecessary_operation` (20). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
