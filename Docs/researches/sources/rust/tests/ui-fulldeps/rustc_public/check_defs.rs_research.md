# Research: sources/rust/tests/ui-fulldeps/rustc_public/check_defs.rs

## Purpose
This ui-fulldeps rustc_public test exercises the stable compiler API around `check_defs`, compiling a small crate and using driver callbacks or `rustc_public` queries to assert compiler-internal facts. Source comments describe: "Test that users are able to use stable mir APIs to retrieve information about crate definitions." Compiletest directives include `run-pass`, `ignore-stage1`, `ignore-cross-compile`, `ignore-remote`, `edition: 2021`.

## Important APIs/Data Structures
- foreign block `extern crate rustc_middle;`
- foreign block `extern crate rustc_driver;`
- foreign block `extern crate rustc_interface;`
- foreign block `extern crate rustc_public;`
- const item `const CRATE_NAME: &str`
- function `fn test_stable_mir() -> ControlFlow<()>`
- function `fn test_fn(instance: Instance, expected_trimmed: &str, expected_qualified: &str, krate: &str)`
- function `fn extract_elem_ty(ty: Ty) -> Ty`
- function `fn test_vec_new(instance: mir::mono::Instance)`
- function `fn get_instances(body: mir::Body) -> Vec<Instance>`
- function `fn main()`
- function `fn generate_input(path: &str) -> std::io::Result<()>`
- Feature gates used: `rustc_private`, `core_intrinsics`
- import `use mir::{TerminatorKind::*, mono::Instance}`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `assert_eq!(main_fn.name(), "input::main");`; `assert_eq!(main_fn.trimmed_name(), "main");`; `assert_eq!(instances.len(), 3);`; `assert_eq!(&trimmed, expected_trimmed);`; `assert_eq!(&qualified, expected_qualified);`; `assert_eq!(intrinsic, trimmed_base);`; `assert!(instance.intrinsic_name().is_none());`

## Dependencies
- compiletest directive `ignore-stage1`
- compiletest directive `ignore-cross-compile`
- compiletest directive `ignore-remote`
- compiletest directive `edition: 2021`
- declares `extern crate rustc_middle`
- declares `extern crate rustc_driver`
- declares `extern crate rustc_interface`
- declares `extern crate rustc_public`
- imports `use mir::{TerminatorKind::*, mono::Instance}`
- imports `use rustc_public::mir::mono::InstanceKind`
- imports `use rustc_public::ty::{RigidTy, Ty, TyKind, UintTy}`
- imports `use rustc_public::*`
- imports `use std::assert_matches`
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
- The source has 136 line(s), keeping the regression surface compact and reviewable.
