# Research: sources/rust/tests/ui-fulldeps/rustc_public/compilation-result.rs

## Purpose
This ui-fulldeps rustc_public test exercises the stable compiler API around `compilation-result`, compiling a small crate and using driver callbacks or `rustc_public` queries to assert compiler-internal facts. Source comments describe: "Test StableMIR behavior when different results are given" "This test will generate and analyze a dummy crate using the stable mir." Compiletest directives include `run-pass`, `ignore-stage1`, `ignore-cross-compile`, `ignore-remote`, `edition: 2021`.

## Important APIs/Data Structures
- foreign block `extern crate rustc_middle;`
- foreign block `extern crate rustc_driver;`
- foreign block `extern crate rustc_interface;`
- foreign block `extern crate rustc_public;`
- function `fn main()`
- function `fn test_continue(args: &[String])`
- function `fn test_break(args: &[String])`
- function `fn test_skipped(args: &[String])`
- function `fn test_failed(args: &[String])`
- function `fn test_captured(args: &[String])`
- function `fn generate_input(path: &str) -> std::io::Result<()>`
- function `fn call_invalid()`
- Feature gates used: `rustc_private`
- import `use std::io::Write`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `assert_eq!(result, Ok(true));`; `assert_eq!(result, Err(rustc_public::CompilerError::Interrupted(false)));`; `assert_eq!(result, Err(rustc_public::CompilerError::Skipped));`; `assert_eq!(result, Err(rustc_public::CompilerError::Failed));`; `assert_eq!(result, Ok(captured.len()));`; `write!(`

## Dependencies
- compiletest directive `ignore-stage1`
- compiletest directive `ignore-cross-compile`
- compiletest directive `ignore-remote`
- compiletest directive `edition: 2021`
- declares `extern crate rustc_middle`
- declares `extern crate rustc_driver`
- declares `extern crate rustc_interface`
- declares `extern crate rustc_public`
- imports `use std::io::Write`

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
- The source has 85 line(s), keeping the regression surface compact and reviewable.
