# Research: sources/rust/tests/ui-fulldeps/rustc_public/check_transform.rs

## Purpose
This ui-fulldeps rustc_public test exercises the stable compiler API around `check_transform`, compiling a small crate and using driver callbacks or `rustc_public` queries to assert compiler-internal facts. Source comments describe: "Test a few methods to transform StableMIR." Compiletest directives include `run-pass`, `ignore-stage1`, `ignore-cross-compile`, `ignore-remote`.

## Important APIs/Data Structures
- foreign block `extern crate rustc_hir;`
- foreign block `extern crate rustc_middle;`
- foreign block `extern crate rustc_driver;`
- foreign block `extern crate rustc_interface;`
- foreign block `extern crate rustc_public;`
- const item `const CRATE_NAME: &str`
- function `fn test_transform() -> ControlFlow<()>`
- function `fn check_msg(body: &Body, expected: &str)`
- function `fn change_panic_msg(mut body: Body, new_msg: &str) -> Body`
- function `fn get_item<'a>(`
- function `fn main()`
- function `fn generate_input(path: &str) -> std::io::Result<()>`
- Feature gates used: `rustc_private`
- import `use rustc_public::mir::alloc::GlobalAlloc`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `assert_eq!(args.len(), 1, "Expected panic message, but found {args:?}");`; `assert!(place.projection.is_empty());`; `Operand::RuntimeChecks(_) => panic!("unexpected runtime checks"),`; `assert_eq!(alloc.provenance.ptrs.len(), 1);`; `assert_eq!(&msg, expected);`; `write!(`; `fn panic_str(msg: &str) {{ panic!("{{}}", msg); }}`

## Dependencies
- compiletest directive `ignore-stage1`
- compiletest directive `ignore-cross-compile`
- compiletest directive `ignore-remote`
- declares `extern crate rustc_hir`
- declares `extern crate rustc_middle`
- declares `extern crate rustc_driver`
- declares `extern crate rustc_interface`
- declares `extern crate rustc_public`
- imports `use rustc_public::mir::alloc::GlobalAlloc`
- imports `use rustc_public::mir::mono::Instance`
- imports `use rustc_public::mir::{Body, ConstOperand, Operand, Rvalue, StatementKind, TerminatorKind}`
- imports `use rustc_public::ty::{ConstantKind, MirConst}`
- imports `use rustc_public::{CrateDef, CrateItems, ItemKind}`
- imports `use std::convert::TryFrom`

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
- The source has 144 line(s), keeping the regression surface compact and reviewable.
