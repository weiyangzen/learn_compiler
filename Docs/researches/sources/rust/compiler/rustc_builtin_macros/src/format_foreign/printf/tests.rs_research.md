# Research: sources/rust/compiler/rustc_builtin_macros/src/format_foreign/printf/tests.rs

## Purpose
This file tests the `printf` foreign-format parser and translator used by formatting diagnostics. It verifies that C-style substitutions are recognized, represented with correct fields and spans, iterated in order, and translated into Rust format syntax where exact-enough mappings exist.

## Important APIs/data structures
The tests import `Format`, `Num`, `Substitution`, `iter_subs`, and private `parse_next_substitution` from the parent `printf` module. Test macros `assert_eq_pnsat!` and `assert_pns_eq_sub!` reduce boilerplate for translation and parsed-structure assertions.

## Control flow
`test_escape` checks no-substitution and `%%` escape cases. `test_parse` feeds many single substitutions into `parse_next_substitution` and asserts parameter, flags, width, precision, length, type, and byte position. `test_iter` verifies repeated scanning through mixed text. `test_translation` checks supported and unsupported conversions, including numeric bases, width/precision, positional parameters, and unsupported `*` or apostrophe flag cases.

## Dependencies
The file depends on the internal `printf` module and `rustc_span::InnerSpan` for exact span assertions. It does not involve the full macro expansion context.

## Integration points
These tests protect the parser used indirectly by `format.rs` to produce suggestions when users write printf syntax in Rust format strings. Failures here indicate diagnostic suggestion regressions rather than core formatting execution failures.

## Risks
The tests encode exact parser interpretations, including fallback handling for unusual inputs. If `printf` support changes, these tests must distinguish between improved supported mappings and unsafe suggestions that should remain rejected.

## Test/build signals
Running the crate's unit tests with `cfg(test)` exercises this file. Build also validates access to private parent-module items because the tests are compiled as a nested module.
