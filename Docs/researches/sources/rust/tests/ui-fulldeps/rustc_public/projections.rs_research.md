# Research: sources/rust/tests/ui-fulldeps/rustc_public/projections.rs

## Purpose
This ui-fulldeps rustc_public test exercises the stable compiler API around `projections`, compiling a small crate and using driver callbacks or `rustc_public` queries to assert compiler-internal facts. Source comments describe: "Tests the Stable MIR projections API" Compiletest directives include `run-pass`, `ignore-stage1`, `ignore-cross-compile`, `ignore-remote`, `edition: 2021`.

## Important APIs/Data Structures
- foreign block `extern crate rustc_hir;`
- foreign block `extern crate rustc_middle;`
- foreign block `extern crate rustc_driver;`
- foreign block `extern crate rustc_interface;`
- foreign block `extern crate rustc_public;`
- const item `const CRATE_NAME: &str`
- function `fn test_place_projections() -> ControlFlow<()>`
- function `fn get_item<'a>(`
- function `fn main()`
- function `fn generate_input(path: &str) -> std::io::Result<()>`
- struct `pub struct Struct1`
- function `pub fn projections(s: &Struct1) -> u8`
- Feature gates used: `rustc_private`
- import `use rustc_public::ItemKind`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `assert_eq!(body.blocks.len(), 4);`; `assert!(local_proj.is_empty());`; `other => panic!(`; `assert!(arg1_proj.is_empty());`; `assert!(arg2_proj.is_empty());`; `panic!(`; `write!(`

## Dependencies
- compiletest directive `ignore-stage1`
- compiletest directive `ignore-cross-compile`
- compiletest directive `ignore-remote`
- compiletest directive `edition: 2021`
- declares `extern crate rustc_hir`
- declares `extern crate rustc_middle`
- declares `extern crate rustc_driver`
- declares `extern crate rustc_interface`
- declares `extern crate rustc_public`
- imports `use rustc_public::ItemKind`
- imports `use rustc_public::crate_def::CrateDef`
- imports `use rustc_public::mir::{ProjectionElem, Rvalue, StatementKind}`
- imports `use rustc_public::ty::{RigidTy, TyKind, UintTy}`
- imports `use std::assert_matches`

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
- The source has 175 line(s), keeping the regression surface compact and reviewable.
