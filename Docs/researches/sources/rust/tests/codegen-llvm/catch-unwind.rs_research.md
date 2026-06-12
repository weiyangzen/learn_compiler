# Research: sources/rust/tests/codegen-llvm/catch-unwind.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for FFI attributes and ABI lowering, panic/unwind/EH lowering, symbol visibility and linkage. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: On x86 the closure is inlined in foo() producing something like define i32 @foo() [...] { tail call void @bar() [...] ret i32 0 } On s390x the closure is also in another function

## Important APIs/data structures
- Compiletest directives: `compile-flags: -Copt-level=3`, `ignore-riscv64 FIXME`, `ignore-s390x FIXME`, `ignore-loongarch64 FIXME`.
- Crate attributes: `crate_type = "lib"`.
- Declared Rust items: function `bar`, function `foo`.
- Foreign ABI declarations: extern "C" `bar`.
- Notable operations exercised: `panic`, `catch_unwind`.

## Control flow
- Exported/stable names anchor FileCheck labels to specific generated LLVM functions or globals.
- ABI-facing declarations or definitions exercise rustc lowering across foreign or explicit calling conventions.
- Unsafe code is used where the test needs raw pointers, FFI, variadics, assembly, or intrinsic-level behavior.
- `CHECK-LABEL` regions define the expected instruction sequence or metadata around individual functions.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- References `std` helpers such as `black_box`, panic, allocation, or formatting support depending on the file.
- Compiletest target/needs gates restrict execution to builders with the required architecture, ABI, features, or runtime support.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 3 FileCheck assertion line(s), making comments an executable part of the test contract.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.
- Stable symbol names connect Rust items to expected LLVM labels and declarations.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Optimized IR expectations can shift when LLVM changes combining, attribute inference, or dead-code elimination.
- Target gates must stay aligned with ABI assumptions in the `CHECK` lines to avoid unrelated builder failures.
- Unsafe and FFI constructs intentionally rely on exact ABI and validity assumptions.

## Test/build signals
- Compiletest metadata: compile-flags: -Copt-level=3; ignore-riscv64 FIXME; ignore-s390x FIXME; ignore-loongarch64 FIXME.
- Representative FileCheck signals: `@foo`; `call void @bar`; `ret i32 0`.
- Source size: 32 line(s); report generated for work item `group_007209` using only the listed source file.
