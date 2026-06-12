# Research: sources/rust/tests/codegen-llvm/cffi/ffi-const.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for FFI attributes and ABI lowering, constant emission and optimization. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior.

## Important APIs/data structures
- Compiletest directives: `compile-flags: -C no-prepopulate-passes`.
- Crate attributes: `crate_type = "lib"`, `feature(ffi_const)`.
- Declared Rust items: function `bar`, function `foo`.
- Foreign ABI declarations: extern "C" `foo`.

## Control flow
- ABI-facing declarations or definitions exercise rustc lowering across foreign or explicit calling conventions.
- Unsafe code is used where the test needs raw pointers, FFI, variadics, assembly, or intrinsic-level behavior.
- `CHECK-LABEL` regions define the expected instruction sequence or metadata around individual functions.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 3 FileCheck assertion line(s), making comments an executable part of the test contract.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Unoptimized lowering expectations can be brittle because they observe rustc/LLVM before cleanup passes normalize IR.
- Unsafe and FFI constructs intentionally rely on exact ABI and validity assumptions.

## Test/build signals
- Compiletest metadata: compile-flags: -C no-prepopulate-passes.
- Representative FileCheck signals: `declare{{.*}}void @foo()`; `attributes [[ATTRS]] = { {{.*}}memory(none){{.*}} }`.
- Source size: 15 line(s); report generated for work item `group_007209` using only the listed source file.
