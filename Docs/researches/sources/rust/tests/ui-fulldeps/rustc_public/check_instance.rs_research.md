# Research: sources/rust/tests/ui-fulldeps/rustc_public/check_instance.rs

## Purpose
This ui-fulldeps rustc_public test exercises the stable compiler API around `check_instance`, compiling a small crate and using driver callbacks or `rustc_public` queries to assert compiler-internal facts. Source comments describe: "Test that users are able to use stable mir APIs to retrieve monomorphized instances" Compiletest directives include `run-pass`, `ignore-stage1`, `ignore-cross-compile`, `ignore-remote`, `edition: 2021`.

## Important APIs/Data Structures
- foreign block `extern crate rustc_middle;`
- foreign block `extern crate rustc_driver;`
- foreign block `extern crate rustc_interface;`
- foreign block `extern crate rustc_public;`
- const item `const CRATE_NAME: &str`
- function `fn test_stable_mir() -> ControlFlow<()>`
- function `fn test_body(body: mir::Body)`
- function `fn main()`
- function `fn generate_input(path: &str) -> std::io::Result<()>`
- struct `struct Foo`
- function `pub fn ty_param<T>(t: &T) -> T where T: Clone`
- function `pub fn const_param<const LEN: usize>(a: [bool`
- ABI strings exercised: `C`
- Feature gates used: `rustc_private`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `assert_eq!(mono.len(), 3, "Expected 3 mono functions");`; `assert_eq!(generic.len(), 2, "Expected 2 generic functions");`; `assert_eq!(instances.len(), mono.len());`; `assert!(generic.iter().all(|item| mir::mono::Instance::try_from(*item).is_err()));`; `assert!(instance.has_body() || (mangled_name == "setpwent"), "Failed: {func:?}");`; `assert!(instance.has_body() ^ instance.is_foreign_item());`; `assert!(!body.locals().is_empty(), "Body must at least have a return local");`
- The file contains 1 `unsafe` occurrence(s), generally around FFI calls, ABI transmute checks, intrinsics, raw pointers, or low-level allocation hooks.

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
- imports `use std::ops::ControlFlow`
- imports `use mir::mono::Instance`
- imports `use mir::TerminatorKind::*`
- imports `use rustc_public::ty::{RigidTy, TyKind}`
- imports `use rustc_public::*`

## Integration Points
- Integrates with the `rustc_public`/stable MIR test surface used by ui-fulldeps to exercise compiler queries from an in-process driver context.
- Compiler API compatibility is the focus; changes in stable MIR names, item IDs, query output, or serialization can break the assertions.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Uses unstable features, so gate names, diagnostics, or stabilization/removal can invalidate expected output.
- Unsafe FFI or intrinsic usage must stay isolated; broadening the example can introduce undefined behavior unrelated to the intended compiler regression.
- Stable MIR/rustc_public APIs are sensitive to compiler-internal representation changes; assertions should stay tied to intended public semantics.

## Test/Build Signals
- Primary test signals: `run-pass`; `ignore-stage1`; `ignore-cross-compile`; `ignore-remote`
- A successful run with no assertion failure or unexpected output is the key signal.
- The source has 136 line(s), keeping the regression surface compact and reviewable.
