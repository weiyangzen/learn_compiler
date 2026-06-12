# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/nameres/tests/imports.rs

## Purpose

This small test file covers import edge cases that do not fit the broader `tests.rs` snapshots. It currently focuses on keyword/raw path renames and primitive type reexports.

## Important APIs and data structures

The file uses the parent `check` helper and `expect!` snapshots. The important resolution concepts are `ModPath` parsing for keyword-like names, `Name` normalization, primitive/builtin type handling, and import representation in `PerNs`.

## Control flow

`kw_path_renames` constructs fixtures with renamed paths involving raw identifiers or keywords and checks that the final def map contains the expected imported names. `primitive_reexport` verifies that primitive builtins can be reexported/imported through ordinary name-resolution paths and appear with the correct namespace information.

## Dependencies

The tests depend on the nameres test harness, fixture parsing, `DefMap::dump`, builtin scope support, and path lowering from syntax into `ModPath`. They indirectly validate `path_resolution.rs` behavior around builtins and `BuiltinShadowMode`.

## Integration points

Keyword and primitive imports are integration points between syntax lowering, name interning, builtin scope lookup, and namespace accounting. These tests help ensure that import syntax accepted by Rust remains visible to downstream type/value resolution.

## Risks

Because the file is intentionally narrow, it can miss broader interactions with globs, preludes, or cross-crate imports. Primitive handling is especially sensitive to shadowing rules: a builtin should be available when appropriate, but module names and explicit definitions may need to take precedence depending on context.

## Test/build signals

Run `nameres::tests::imports` in the `hir-def` test suite. The expected `DefMap::dump` output is the primary build signal; failures usually indicate path parsing, builtin lookup, or import namespace changes.
