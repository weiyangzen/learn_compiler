# Research: sources/rust/library/stdarch/crates/stdarch-gen-arm/src/wildstring.rs

## Purpose

`wildstring.rs` implements strings that can contain generator wildcards. It parses brace-delimited placeholders, preserves literal segments, resolves wildcards through a `LocalContext` into selected type representations or substitutions, and converts fully resolved strings into token streams.

## Important APIs and Data Structures

- `WildStringPart` is either literal `String` text or a `Wildcard`.
- `WildString(Vec<WildStringPart>)` stores an ordered sequence of literal and wildcard parts.
- Inspection and editing helpers include `has_wildcards()`, `wildcards()`, `iter()`, `iter_mut()`, `starts_with()`, `prepend_str()`, `push_str()`, `push_wildcard()`, `is_empty()`, and `replace()`.
- Build helpers include `build_acle()`, `build_neon_intrinsic_signature()`, and `build(ctx, repr)`.
- `make_default_build()` resolves a wildcard by trying context substitutions first and then context type wildcards.
- `FromStr`, `Display`, and `ToTokens` provide parsing, serialization, and code-generation integration.

## Control Flow

`FromStr` uses a small state machine over character indices. Normal text is accumulated as literal parts. Single braces open and close wildcards, doubled braces escape literal braces, empty wildcards are rejected, and nested braces are only supported inside wildcard content for scale expressions such as `{type[0] as {type[1]}}`.

`build()` walks all parts and replaces wildcard parts with resolved literal strings. For ACLE and LLVM representations, NEON type wildcards with suffix modifiers are resolved through `make_neon_suffix()`, while all other wildcards use default context resolution. Other representations use default resolution for every wildcard. `build_neon_intrinsic_signature()` is a narrower helper for NEON signature naming with the same suffix-special-case behavior.

`ToTokens` asserts that no wildcards remain, converts the final string to a Rust string literal token, and appends it to the output token stream.

## Dependencies

The module depends on `crate::context::LocalContext` for wildcard resolution, `crate::fn_suffix::make_neon_suffix` for NEON-specific suffix rendering, `crate::typekinds::{ToRepr, TypeRepr}` for representation selection, and `crate::wildcards::Wildcard` for parsed placeholders. It uses `itertools::join`, `serde_with` string serialization, `proc_macro2`, `quote`, and the unstable `std::str::pattern::Pattern` API for `replace()`.

## Integration Points

Wild strings are used anywhere generator specs need names, argument identifiers, LLVM links, or expressions that depend on type substitutions. `predicate_forms.rs` scans `WildString` instances for predicate-form wildcards. `typekinds.rs` and `wildcards.rs` provide the type and wildcard syntax that this parser embeds. Resolved wild strings can be quoted directly into generated Rust code after all wildcards have been built.

## Risks

`make_default_build()` unwraps after trying substitutions and type wildcards, so unresolved wildcards panic. `build_neon_intrinsic_signature()` also unwraps NEON suffix type resolution. `ToTokens` panics if called before all wildcards are resolved. The custom parser has precise escaping rules, so malformed braces or unsupported nesting produce parse errors that spec authors must fix. `replace()` only changes literal string parts and deliberately leaves wildcard parts unchanged.

## Test and Build Signals

The local test module covers empty and plain strings, escaped braces, wildcard boundaries, recursive scale wildcards, solitaire wildcards, invalid empty/open/close wildcard cases, and consecutive wildcards. Broader signals include successful YAML deserialization of wildcard-bearing strings, successful context resolution during generator variant building, and no `ToTokens` assertions from unresolved wildcards during code emission.
