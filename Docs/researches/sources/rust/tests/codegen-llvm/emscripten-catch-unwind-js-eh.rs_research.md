# Research: sources/rust/tests/codegen-llvm/emscripten-catch-unwind-js-eh.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for panic/unwind/EH lowering, constant emission and optimization, symbol visibility and linkage. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: Emscripten has its own unique implementation of catch_unwind (in `codegen_emcc_try`), make sure it generates something reasonable.

## Important APIs/data structures
- Compiletest directives: `compile-flags: -Copt-level=3 --target wasm32-unknown-emscripten -Z emscripten-wasm-eh=false`, `needs-llvm-components: webassembly`.
- Crate attributes: `feature(no_core, lang_items, intrinsics, rustc_attrs)`, `crate_type = "lib"`, `no_std`, `no_core`.
- Declared Rust items: function `size_of`, function `catch_unwind`, function `ptr_size`, function `test_catch_unwind`, trait `PointeeSized`, trait `MetaSized`, trait `Sized`, trait `Freeze`, trait `Copy`, impl `Copy for *mut T`, constant/static `fn`.
- Notable operations exercised: `catch_unwind`.

## Control flow
- Exported/stable names anchor FileCheck labels to specific generated LLVM functions or globals.
- Unsafe code is used where the test needs raw pointers, FFI, variadics, assembly, or intrinsic-level behavior.
- Loops or repeated operations are present to make the intended lowering visible.
- `CHECK-LABEL` regions define the expected instruction sequence or metadata around individual functions.

## Dependencies
- Uses `#![no_std]` and therefore depends mainly on `core` plus compiler-provided items.
- Compiletest target/needs gates restrict execution to builders with the required architecture, ABI, features, or runtime support.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 15 FileCheck assertion line(s), making comments an executable part of the test contract.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.
- Stable symbol names connect Rust items to expected LLVM labels and declarations.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Optimized IR expectations can shift when LLVM changes combining, attribute inference, or dead-code elimination.
- Target gates must stay aligned with ABI assumptions in the `CHECK` lines to avoid unrelated builder failures.
- Unsafe and FFI constructs intentionally rely on exact ABI and validity assumptions.

## Test/build signals
- Compiletest metadata: compile-flags: -Copt-level=3 --target wasm32-unknown-emscripten -Z emscripten-wasm-eh=false; needs-llvm-components: webassembly.
- Representative FileCheck signals: `@ptr_size`; `ret [[PTR_SIZE:.*]]`; `@test_catch_unwind`; `[[IS_RUST_EXN:%.*]] = icmp eq {{.*}}[[SELECTOR]]`; `store ptr [[EXCEPTION]], ptr [[ALLOCA]]`.
- Source size: 71 line(s); report generated for work item `group_007209` using only the listed source file.
