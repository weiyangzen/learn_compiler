# Research: sources/rust/tests/ui-fulldeps/rustc_public/check_intrinsics.rs

## Purpose
This ui-fulldeps rustc_public test exercises the stable compiler API around `check_intrinsics`, compiling a small crate and using driver callbacks or `rustc_public` queries to assert compiler-internal facts. Source comments describe: "Test information regarding intrinsics and ensure we can retrieve the fallback body if it exists." "This tests relies on the intrinsics implementation, and requires one intrinsic with and one" Compiletest directives include `run-pass`, `ignore-stage1`, `ignore-cross-compile`, `ignore-remote`.

## Important APIs/Data Structures
- foreign block `extern crate rustc_middle;`
- foreign block `extern crate rustc_hir;`
- foreign block `extern crate rustc_driver;`
- foreign block `extern crate rustc_interface;`
- foreign block `extern crate rustc_public;`
- function `fn test_intrinsics() -> ControlFlow<()>`
- function `fn check_instance(instance: &Instance)`
- function `fn check_def(fn_def: FnDef)`
- struct `struct CallsVisitor<'a>`
- impl block `impl<'a> MirVisitor for CallsVisitor<'a>`
- function `fn visit_terminator(&mut self, term: &Terminator, _loc: Location)`
- function `fn main()`
- Feature gates used: `rustc_private`, `core_intrinsics`
- import `use rustc_public::mir::mono::{Instance, InstanceKind}`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `assert_eq!(calls.len(), 3, "Expected 3 calls, but found: {calls:?}");`; `assert_eq!(instance.kind, InstanceKind::Intrinsic);`; `assert!(!body.blocks.is_empty());`; `assert_eq!(&name, "select_unpredictable");`; `assert!(instance.body().is_none());`; `assert!(fn_def.is_intrinsic());`; `assert_eq!(fn_def, intrinsic.into());`
- The file contains 2 `unsafe` occurrence(s), generally around FFI calls, ABI transmute checks, intrinsics, raw pointers, or low-level allocation hooks.

## Dependencies
- compiletest directive `ignore-stage1`
- compiletest directive `ignore-cross-compile`
- compiletest directive `ignore-remote`
- declares `extern crate rustc_middle`
- declares `extern crate rustc_hir`
- declares `extern crate rustc_driver`
- declares `extern crate rustc_interface`
- declares `extern crate rustc_public`
- imports `use rustc_public::mir::mono::{Instance, InstanceKind}`
- imports `use rustc_public::mir::visit::{Location, MirVisitor}`
- imports `use rustc_public::mir::{LocalDecl, Terminator, TerminatorKind}`
- imports `use rustc_public::ty::{FnDef, GenericArgs, RigidTy, TyKind}`
- imports `use std::assert_matches`
- imports `use std::convert::TryFrom`

## Integration Points
- Integrates with the `rustc_public`/stable MIR test surface used by ui-fulldeps to exercise compiler queries from an in-process driver context.
- Compiler API compatibility is the focus; changes in stable MIR names, item IDs, query output, or serialization can break the assertions.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- Uses unstable features, so gate names, diagnostics, or stabilization/removal can invalidate expected output.
- Unsafe FFI or intrinsic usage must stay isolated; broadening the example can introduce undefined behavior unrelated to the intended compiler regression.
- Stable MIR/rustc_public APIs are sensitive to compiler-internal representation changes; assertions should stay tied to intended public semantics.

## Test/Build Signals
- Primary test signals: `run-pass`; `ignore-stage1`; `ignore-cross-compile`; `ignore-remote`
- A successful run with no assertion failure or unexpected output is the key signal.
- The source has 136 line(s), keeping the regression surface compact and reviewable.
