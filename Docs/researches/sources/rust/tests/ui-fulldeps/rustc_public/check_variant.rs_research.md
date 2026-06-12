# Research: sources/rust/tests/ui-fulldeps/rustc_public/check_variant.rs

## Purpose
This ui-fulldeps rustc_public test exercises the stable compiler API around `check_variant`, compiling a small crate and using driver callbacks or `rustc_public` queries to assert compiler-internal facts. Source comments describe: "Test that users are able to use stable mir APIs to retrieve" "discriminant value and type for AdtDef and Coroutine variants" Compiletest directives include `run-pass`, `ignore-stage1`, `ignore-cross-compile`, `ignore-remote`, `edition: 2024`.

## Important APIs/Data Structures
- foreign block `extern crate rustc_middle;`
- foreign block `extern crate rustc_driver;`
- foreign block `extern crate rustc_interface;`
- foreign block `extern crate rustc_public;`
- const item `const CRATE_NAME: &str`
- function `fn test_def_tys() -> ControlFlow<()>`
- function `fn check_adt_mono()`
- function `fn check_adt_poly()`
- function `fn check_adt_poly2()`
- function `fn get_fn(name: &str) -> CrateItem`
- function `fn check_statement_is_aggregate_assign(`
- function `fn main()`
- Feature gates used: `rustc_private`
- import `use std::io::Write`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `assert_eq!(discr.val, expected_discr_val);`; `assert_eq!(discr.ty, Ty::from_rigid_kind(expected_discr_ty));`; `write!(`; `black_box(Mono::A);`; `black_box(Mono::B(6));`; `black_box(Mono::C {{a: 1, b: 10 }});`; `black_box(Poly::<i32>::A);`

## Dependencies
- compiletest directive `ignore-stage1`
- compiletest directive `ignore-cross-compile`
- compiletest directive `ignore-remote`
- compiletest directive `edition: 2024`
- declares `extern crate rustc_middle`
- declares `extern crate rustc_driver`
- declares `extern crate rustc_interface`
- declares `extern crate rustc_public`
- imports `use std::io::Write`
- imports `use std::ops::ControlFlow`
- imports `use rustc_public::CrateItem`
- imports `use rustc_public::crate_def::CrateDef`
- imports `use rustc_public::mir::{AggregateKind, Rvalue, Statement, StatementKind}`
- imports `use rustc_public::ty::{IntTy, RigidTy, Ty}`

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
- The source has 182 line(s), keeping the regression surface compact and reviewable.
