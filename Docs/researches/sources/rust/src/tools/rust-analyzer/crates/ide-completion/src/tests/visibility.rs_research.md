# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/tests/visibility.rs

## Purpose
This file tests completions in visibility modifier syntax and visibility-aware path suggestions. It also verifies how normal completion differs when private editable dependencies are enabled.

## Important APIs/data structures
The tests use `expect_test::expect` and harness functions `check`, `check_with_private_editable`, and `check_with_trigger_character`. Fixtures cover `pub(...)`, `pub(in ...)`, qualified module paths in visibility restrictions, public/private functions across crates, plain `use`, and `pub use`.

## Control flow
Visibility syntax tests place `$0` inside `pub(...)` and assert keyword/module candidates, sometimes simulating the `(` trigger character. Cross-crate tests define inner, intermediate, and consuming crates, then compare completions for `foo::$0` with ordinary visibility versus private-editable mode.

## Dependencies
The file depends on parser context for visibility modifiers, module path resolution, trigger-character handling, privacy checking, crate graph fixtures, and the private-editable configuration used by the test harness.

## Integration points
The tests connect completion with Rust visibility grammar and workspace privacy rules. They guard both modifier authoring (`pub(in crate::...)`) and symbol completion across dependencies where private editable crates may expose more candidates to the editor.

## Risks
Visibility paths are a restricted path context and must not show arbitrary items. Privacy changes can alter whether re-exported or privately imported symbols appear. Trigger-character handling in `pub(` can regress independently from ordinary invocation.

## Test/build signals
The focused signals are `empty_pub`, `after_in_kw`, `qualified`, `use_inner_public_function`, `pub_use_inner_public_function`, `use_inner_public_function_private_editable`, and `pub_use_inner_public_function_private_editable`.
