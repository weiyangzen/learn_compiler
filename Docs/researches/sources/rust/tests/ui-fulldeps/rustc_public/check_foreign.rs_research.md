# Research: sources/rust/tests/ui-fulldeps/rustc_public/check_foreign.rs

## Purpose
This ui-fulldeps rustc_public test exercises the stable compiler API around `check_foreign`, compiling a small crate and using driver callbacks or `rustc_public` queries to assert compiler-internal facts. Source comments describe: "Test retrieval and kinds of foreign items." Compiletest directives include `run-pass`, `ignore-stage1`, `ignore-cross-compile`, `ignore-remote`, `edition: 2021`.

## Important APIs/Data Structures
- foreign block `extern crate rustc_middle;`
- foreign block `extern crate rustc_driver;`
- foreign block `extern crate rustc_interface;`
- foreign block `extern crate rustc_public;`
- foreign block `extern crate rustc_span;`
- const item `const CRATE_NAME: &str`
- function `fn test_foreign() -> ControlFlow<()>`
- function `fn main()`
- function `fn generate_input(path: &str) -> std::io::Result<()>`
- foreign block `extern "Rust"`
- function `fn rust_foo(x: i32) -> i32`
- foreign block `extern "C"`
- ABI strings exercised: `Rust`, `C`
- Feature gates used: `rustc_private`, `extern_types`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `assert_eq!(mods.len(), 2);`; `assert_eq!(rust_mod.items().len(), 1);`; `assert_eq!(c_items.len(), 3);`; `write!(`

## Dependencies
- compiletest directive `ignore-stage1`
- compiletest directive `ignore-cross-compile`
- compiletest directive `ignore-remote`
- compiletest directive `edition: 2021`
- declares `extern crate rustc_middle`
- declares `extern crate rustc_driver`
- declares `extern crate rustc_interface`
- declares `extern crate rustc_public`
- declares `extern crate rustc_span`
- imports `use rustc_public::{`
- imports `use std::assert_matches`
- imports `use std::io::Write`
- imports `use std::ops::ControlFlow`
- depends on target ABI lowering for `Rust`, `C`

## Integration Points
- Integrates with the `rustc_public`/stable MIR test surface used by ui-fulldeps to exercise compiler queries from an in-process driver context.
- Compiler API compatibility is the focus; changes in stable MIR names, item IDs, query output, or serialization can break the assertions.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Uses unstable features, so gate names, diagnostics, or stabilization/removal can invalidate expected output.
- Stable MIR/rustc_public APIs are sensitive to compiler-internal representation changes; assertions should stay tied to intended public semantics.

## Test/Build Signals
- Primary test signals: `run-pass`; `ignore-stage1`; `ignore-cross-compile`; `ignore-remote`
- A successful run with no assertion failure or unexpected output is the key signal.
- The source has 88 line(s), keeping the regression surface compact and reviewable.
