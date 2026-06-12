# Research: sources/rust/tests/ui-fulldeps/rustc_public/smir_visitor.rs

## Purpose
This ui-fulldeps rustc_public test exercises the stable compiler API around `smir_visitor`, compiling a small crate and using driver callbacks or `rustc_public` queries to assert compiler-internal facts. Source comments describe: "Sanity check Stable MIR Visitor" Compiletest directives include `run-pass`, `ignore-stage1`, `ignore-cross-compile`, `ignore-remote`, `edition: 2021`.

## Important APIs/Data Structures
- foreign block `extern crate rustc_middle;`
- foreign block `extern crate rustc_driver;`
- foreign block `extern crate rustc_interface;`
- foreign block `extern crate rustc_public;`
- const item `const CRATE_NAME: &str`
- function `fn test_visitor() -> ControlFlow<()>`
- struct `struct TestVisitor<'a>`
- impl block `impl<'a> TestVisitor<'a>`
- function `fn collect(body: &'a mir::Body) -> TestVisitor<'a>`
- impl block `impl<'a> mir::MirVisitor for TestVisitor<'a>`
- function `fn visit_ty(&mut self, ty: &ty::Ty, _location: mir::visit::Location)`
- function `fn visit_ret_decl(&mut self, local: mir::Local, decl: &mir::LocalDecl)`
- Feature gates used: `rustc_private`
- import `use rustc_public::mir::MirVisitor`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `assert!(main_visitor.ret_val.is_some());`; `assert!(main_visitor.args.is_empty());`; `assert!(main_visitor.tys.contains(&main_visitor.ret_val.unwrap().ty));`; `assert!(!main_visitor.calls.is_empty());`; `assert!(exit_fn.mangled_name().contains("exit_fn"), "Unexpected last function: {exit_fn:?}");`; `assert!(exit_visitor.ret_val.is_some());`; `assert_eq!(exit_visitor.args.len(), 1);`

## Dependencies
- compiletest directive `ignore-stage1`
- compiletest directive `ignore-cross-compile`
- compiletest directive `ignore-remote`
- compiletest directive `edition: 2021`
- declares `extern crate rustc_middle`
- declares `extern crate rustc_driver`
- declares `extern crate rustc_interface`
- declares `extern crate rustc_public`
- imports `use rustc_public::mir::MirVisitor`
- imports `use rustc_public::mir::MutMirVisitor`
- imports `use rustc_public::*`
- imports `use std::collections::HashSet`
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
- The source has 222 line(s), keeping the regression surface compact and reviewable.
