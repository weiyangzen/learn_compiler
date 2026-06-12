# Research: sources/rust/tests/codegen-llvm/direct-access-external-data.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for FFI attributes and ABI lowering, constant emission and optimization, symbol visibility and linkage. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: DEFAULT-SAME: dso_local PIE-NOT: dso_local DIRECT-SAME: dso_local INDIRECT-NOT: dso_local When "linkage" is used, we generate an indirection global. Check dso_local is still applied to the actual global.

## Important APIs/data structures
- Compiletest directives: `ignore-loongarch64 (handles dso_local differently)`, `ignore-powerpc64 (handles dso_local differently)`, `ignore-apple (handles dso_local differently)`, `revisions: DEFAULT PIE DIRECT INDIRECT`, `[DEFAULT] compile-flags: -C relocation-model=static`, `[PIE] compile-flags: -C relocation-model=pie`, `[DIRECT] compile-flags: -C relocation-model=pie -Z direct-access-external-data=yes`, `[INDIRECT] compile-flags: -C relocation-model=static -Z direct-access-external-data=no`.
- Crate attributes: `crate_type = "rlib"`, `feature(linkage)`.
- Declared Rust items: function `refer`.
- Notable operations exercised: `black_box`.

## Control flow
- Exported/stable names anchor FileCheck labels to specific generated LLVM functions or globals.
- ABI-facing declarations or definitions exercise rustc lowering across foreign or explicit calling conventions.
- Unsafe code is used where the test needs raw pointers, FFI, variadics, assembly, or intrinsic-level behavior.

## Dependencies
- Uses the normal Rust test environment unless compile flags or attributes narrow it.
- References `core` APIs directly.
- Compiletest target/needs gates restrict execution to builders with the required architecture, ABI, features, or runtime support.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 6 FileCheck assertion line(s), making comments an executable part of the test contract.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.
- Stable symbol names connect Rust items to expected LLVM labels and declarations.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Target gates must stay aligned with ABI assumptions in the `CHECK` lines to avoid unrelated builder failures.
- Unsafe and FFI constructs intentionally rely on exact ABI and validity assumptions.

## Test/build signals
- Compiletest metadata: ignore-loongarch64 (handles dso_local differently); ignore-powerpc64 (handles dso_local differently); ignore-apple (handles dso_local differently); revisions: DEFAULT PIE DIRECT INDIRECT; [DEFAULT] compile-flags: -C relocation-model=static; [PIE] compile-flags: -C relocation-model=pie; [DIRECT] compile-flags: -C relocation-model=pie -Z direct-access-external-data=yes; plus 1 more.
- Representative FileCheck signals: `@VAR = external`; `@EXTERNAL = external`; `@WEAK = extern_weak`.
- Source size: 49 line(s); report generated for work item `group_007209` using only the listed source file.
