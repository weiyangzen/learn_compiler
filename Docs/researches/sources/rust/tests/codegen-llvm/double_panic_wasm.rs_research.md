# Research: sources/rust/tests/codegen-llvm/double_panic_wasm.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for panic/unwind/EH lowering, symbol visibility and linkage. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: Test that `panic_in_cleanup` is called on webassembly targets when a panic occurs in a destructor during unwinding.

## Important APIs/data structures
- Compiletest directives: `compile-flags: -C panic=unwind -Copt-level=0`, `needs-unwind`, `only-wasm32`.
- Crate attributes: `crate_type = "lib"`.
- Declared Rust items: function `may_panic`, function `drop`, function `double_panic`, struct `PanicOnDrop`, impl `Drop for PanicOnDrop`.
- Foreign ABI declarations: extern "Rust" `may_panic`.
- Notable operations exercised: `panic`.

## Control flow
- Exported/stable names anchor FileCheck labels to specific generated LLVM functions or globals.
- ABI-facing declarations or definitions exercise rustc lowering across foreign or explicit calling conventions.
- Unsafe code is used where the test needs raw pointers, FFI, variadics, assembly, or intrinsic-level behavior.
- Loops or repeated operations are present to make the intended lowering visible.
- `CHECK-LABEL` regions define the expected instruction sequence or metadata around individual functions.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- Compiletest target/needs gates restrict execution to builders with the required architecture, ABI, features, or runtime support.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 7 FileCheck assertion line(s), making comments an executable part of the test contract.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.
- Stable symbol names connect Rust items to expected LLVM labels and declarations.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Unoptimized lowering expectations can be brittle because they observe rustc/LLVM before cleanup passes normalize IR.
- Target gates must stay aligned with ABI assumptions in the `CHECK` lines to avoid unrelated builder failures.
- Unsafe and FFI constructs intentionally rely on exact ABI and validity assumptions.

## Test/build signals
- Compiletest metadata: compile-flags: -C panic=unwind -Copt-level=0; needs-unwind; only-wasm32.
- Representative FileCheck signals: `@double_panic`; `call void @{{.*panic_in_cleanup}}`.
- Source size: 34 line(s); report generated for work item `group_007209` using only the listed source file.
