# Research: sources/rust/tests/ui-fulldeps/rustc_public/crate-info.rs

## Purpose
This ui-fulldeps rustc_public test exercises the stable compiler API around `crate-info`, compiling a small crate and using driver callbacks or `rustc_public` queries to assert compiler-internal facts. Source comments describe: "Test that users are able to use stable mir APIs to retrieve information of the current crate" Compiletest directives include `run-pass`, `ignore-stage1`, `ignore-cross-compile`, `ignore-remote`, `edition: 2021`.

## Important APIs/Data Structures
- foreign block `extern crate rustc_hir;`
- foreign block `extern crate rustc_middle;`
- foreign block `extern crate rustc_driver;`
- foreign block `extern crate rustc_interface;`
- foreign block `extern crate rustc_public;`
- const item `const CRATE_NAME: &str`
- function `fn test_stable_mir() -> ControlFlow<()>`
- function `fn get_item<'a>(`
- function `fn main()`
- function `fn generate_input(path: &str) -> std::io::Result<()>`
- const item `pub const FOO: u32`
- function `fn generic<T, const U: usize>(t: T) -> [()`
- Feature gates used: `rustc_private`
- import `use rustc_hir::def::DefKind`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `assert_eq!(&local.name, CRATE_NAME);`; `assert_eq!(rustc_public::entry_fn(), None);`; `assert!(get_item(&items, (DefKind::Fn, "input::foo::bar")).is_some());`; `assert!(rustc_public::find_crates("std").len() == 1);`; `assert_eq!(body.locals().len(), 2);`; `assert_eq!(body.blocks.len(), 1);`; `assert_eq!(block.statements.len(), 1);`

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
- imports `use rustc_hir::def::DefKind`
- imports `use rustc_public::ItemKind`
- imports `use rustc_public::crate_def::CrateDef`
- imports `use rustc_public::mir::mono::Instance`
- imports `use rustc_public::ty::{RigidTy, TyKind}`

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
- The source has 260 line(s), keeping the regression surface compact and reviewable.
