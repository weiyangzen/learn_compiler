# Research: sources/rust/tests/ui-fulldeps/rustc_public/check_fn_attrs.rs

## Purpose
This ui-fulldeps rustc_public test exercises the stable compiler API around `check_fn_attrs`, compiling a small crate and using driver callbacks or `rustc_public` queries to assert compiler-internal facts. Source comments describe: "Test that users are able to query function-level constness and asyncness." Compiletest directives include `run-pass`, `ignore-stage1`, `ignore-cross-compile`, `ignore-remote`, `edition: 2021`.

## Important APIs/Data Structures
- foreign block `extern crate rustc_driver;`
- foreign block `extern crate rustc_interface;`
- foreign block `extern crate rustc_middle;`
- foreign block `extern crate rustc_public;`
- const item `const CRATE_NAME: &str`
- function `fn test_stable_mir() -> ControlFlow<()>`
- function `fn check_fn(fns: &[FnDef], name: &str, constness: Constness, asyncness: Asyncness)`
- function `fn main()`
- function `fn generate_input(path: &str) -> std::io::Result<()>`
- const item `pub const fn const_sync() -> u32 {{`
- function `pub fn plain() -> u32`
- struct `pub struct Widget`
- Feature gates used: `rustc_private`
- import `use rustc_public::crate_def::CrateDef`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `fns.iter().find(|def| def.name() == name).unwrap_or_else(|| panic!("missing {name}"));`; `assert_eq!(fn_def.constness(), constness, "wrong constness for {}", fn_def.name());`; `assert_eq!(fn_def.asyncness(), asyncness, "wrong asyncness for {}", fn_def.name());`; `write!(`

## Dependencies
- compiletest directive `ignore-stage1`
- compiletest directive `ignore-cross-compile`
- compiletest directive `ignore-remote`
- compiletest directive `edition: 2021`
- declares `extern crate rustc_driver`
- declares `extern crate rustc_interface`
- declares `extern crate rustc_middle`
- declares `extern crate rustc_public`
- imports `use rustc_public::crate_def::CrateDef`
- imports `use rustc_public::ty::{Asyncness, Constness, FnDef}`
- imports `use std::io::Write`
- imports `use std::ops::ControlFlow`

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
- The source has 93 line(s), keeping the regression surface compact and reviewable.
