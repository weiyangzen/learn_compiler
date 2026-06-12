# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/diagnostics/decl_check/case_conv.rs

## Purpose
`case_conv.rs` implements identifier case detection and conversion helpers used by declaration-name diagnostics. It determines whether names already satisfy Rust naming conventions and returns suggested replacements when they do not.

## Important APIs/Data Structures
- `to_camel_case(ident)` returns `None` for existing upper camel case or a converted string otherwise.
- `to_lower_snake_case(ident)` returns `None` for existing lower snake case, lowercases existing upper snake case directly, or delegates to `stdx`.
- `to_upper_snake_case(ident)` returns `None` for existing upper snake case, uppercases existing lower snake case directly, or delegates to `stdx`.
- Internal predicates are `is_camel_case`, `is_lower_snake_case`, `is_upper_snake_case`, and generic `is_snake_case`.

## Control Flow
Each public conversion first checks whether the input already matches the requested convention. Snake-case conversions include fast paths for the opposite snake-case form so a simple case conversion is enough. Otherwise the function delegates to `stdx` conversion helpers.

`is_camel_case` trims leading and trailing underscores, accepts empty results, rejects double underscores, and rejects transitions where a cased character touches an underscore. `is_snake_case` trims outer underscores, rejects repeated internal underscores, and rejects characters detected by the supplied wrong-case predicate.

## Dependencies
- `stdx::to_camel_case`, `stdx::to_lower_snake_case`, and `stdx::to_upper_snake_case` provide conversion behavior.
- `stdx::char_has_case` is used by camel-case detection to avoid assuming all scripts have uppercase/lowercase distinctions.
- The test module uses `expect_test` to pin conversion outputs.

## Integration Points
- `decl_check.rs` imports these helpers to build `IncorrectCase` suggestions for declarations, fields, variants, parameters, and bindings.
- Returning `None` is meaningful: callers interpret it as "already correct" and skip diagnostics.
- Unicode-aware behavior affects all declaration-case diagnostics, not just ASCII Rust identifiers.

## Risks
- The functions intentionally mirror rustc lint behavior; divergence from rustc can produce different diagnostics from the compiler.
- Unicode case mappings can expand strings, as with uppercase sharp-s, so callers must treat suggestions as arbitrary strings.
- Trimming outer underscores means names like `_CamelCase` may be considered acceptable camel case.
- The simple wrong-case predicate in `is_snake_case` relies on character case APIs and does not encode every naming convention nuance.

## Test/Build Signals
- Unit tests cover lower snake, upper snake, camel case, repeated underscores, numeric segments, leading/trailing underscores, and selected Unicode cases.
- Any change in `stdx` conversion behavior should surface through these expect tests.
- Build success confirms the helpers remain crate-private and usable from `decl_check.rs`.
