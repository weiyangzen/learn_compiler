# Research: sources/rust/tests/ui-fulldeps/rustc_public/check_trait_queries.rs

## Purpose
This ui-fulldeps rustc_public test exercises the stable compiler API around `check_trait_queries`, compiling a small crate and using driver callbacks or `rustc_public` queries to assert compiler-internal facts. Source comments describe: "Test that users are able to retrieve information about trait declarations and implementations." "This function uses the Stable MIR APIs to get information about the test crate." Compiletest directives include `run-pass`, `ignore-stage1`, `ignore-cross-compile`, `ignore-remote`, `edition: 2021`.

## Important APIs/Data Structures
- foreign block `extern crate rustc_middle;`
- foreign block `extern crate rustc_driver;`
- foreign block `extern crate rustc_interface;`
- foreign block `extern crate rustc_public;`
- const item `const CRATE_NAME: &str`
- function `fn test_traits() -> ControlFlow<()>`
- function `fn assert_impl(impl_names: &HashSet<String>, target: &str)`
- function `fn main()`
- function `fn generate_input(path: &str) -> std::io::Result<()>`
- struct `pub struct Positive`
- impl block `impl TryFrom<u64> for Positive`
- type alias `type Error`
- Feature gates used: `rustc_private`
- import `use rustc_public::CrateDef`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `assert_eq!(local_traits.len(), 1, "Expected `Max` trait, but found {:?}", local_traits);`; `assert_eq!(&local_traits[0].trimmed_name(), "Max");`; `assert!(all_traits.len() > local_traits.len());`; `assert!(`; `assert!(all_impls.len() > local_impls.len());`; `write!(`

## Dependencies
- compiletest directive `ignore-stage1`
- compiletest directive `ignore-cross-compile`
- compiletest directive `ignore-remote`
- compiletest directive `edition: 2021`
- declares `extern crate rustc_middle`
- declares `extern crate rustc_driver`
- declares `extern crate rustc_interface`
- declares `extern crate rustc_public`
- imports `use rustc_public::CrateDef`
- imports `use std::collections::HashSet`
- imports `use std::io::Write`
- imports `use std::ops::ControlFlow`
- imports `use std::convert::TryFrom`

## Integration Points
- Integrates with the `rustc_public`/stable MIR test surface used by ui-fulldeps to exercise compiler queries from an in-process driver context.
- Compiler API compatibility is the focus; changes in stable MIR names, item IDs, query output, or serialization can break the assertions.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- Uses unstable features, so gate names, diagnostics, or stabilization/removal can invalidate expected output.
- Stable MIR/rustc_public APIs are sensitive to compiler-internal representation changes; assertions should stay tied to intended public semantics.

## Test/Build Signals
- Primary test signals: `run-pass`; `ignore-stage1`; `ignore-cross-compile`; `ignore-remote`
- A successful run with no assertion failure or unexpected output is the key signal.
- The source has 121 line(s), keeping the regression surface compact and reviewable.
