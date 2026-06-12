# Research: sources/rust-clippy/tests/ui/wildcard_imports.rs

## Purpose
Edition 2015 test for replacing wildcard imports with explicit imports, including local modules, external helper crates, prelude exceptions, macros, and `super::*` paths.

## Important APIs/Data Structures
Primary lint: `clippy::wildcard_imports`. Uses local modules `fn_mod`, `mod_mod`, `multi_fn_mod`, `struct_mod`, macro `double_struct_import_test!`, external `wildcard_imports_helper`, and many `use ...::*` forms.

## Control Flow
Top-level, function-local, nested, weirdly formatted, and `super` wildcard imports trigger. Prelude imports, test cfg modules, and underscore-only imports provide controls.

## Dependencies
Depends on auxiliary `wildcard_imports_helper.rs`, Rust 2015 module rules, and unused-import diagnostics.

## Integration Points
Validates import resolution and suggestion generation across scopes, reexports, macro use, external crates, and test-only modules.

## Risks
Fixes can miss macro dependencies or mishandle edition-specific path resolution.

## Test/Build Signals
`//@edition:2015` and `//~` comments drive UI expectations.
