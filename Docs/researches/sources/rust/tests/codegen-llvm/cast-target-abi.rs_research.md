# Research: sources/rust/tests/codegen-llvm/cast-target-abi.rs

## Purpose
This Rust compiletest source is a focused `codegen-llvm` regression test for FFI attributes and ABI lowering, inlining/linkage behavior, symbol visibility and linkage. It is compiled to LLVM IR and validated through FileCheck annotations, so the source primarily protects compiler output shape rather than runtime behavior. The file comments call out: Tests that arguments with `PassMode::Cast` are handled correctly. This struct will be passed as a single `i64` or `i32`. This may be (if `i64)) larger than the Rust layout, which is just `{ i16, i16 }`.

## Important APIs/data structures
- Compiletest directives: `add-minicore`, `revisions:aarch64 loongarch64 powerpc64 sparc64 x86_64`, `compile-flags: -Copt-level=3 -Cno-prepopulate-passes -Zlint-llvm-ir`, `[aarch64] compile-flags: --target aarch64-unknown-linux-gnu`, `[aarch64] needs-llvm-components: aarch64`, `[loongarch64] compile-flags: --target loongarch64-unknown-linux-gnu`, `[loongarch64] needs-llvm-components: loongarch`, `[powerpc64] compile-flags: --target powerpc64-unknown-linux-gnu``, plus 5 more directive(s).
- Crate attributes: `feature(no_core, lang_items)`, `crate_type = "lib"`, `no_std`, `no_core`.
- Use declarations and external crate links: `extern crate minicore`, `use minicore::*`.
- Declared Rust items: function `receives_twou16s`, function `returns_twou16s`, function `receives_fiveu16s`, function `returns_fiveu16s`, function `receives_doubledouble`, function `returns_doubledouble`, function `receives_three32s`, function `returns_three32s`, function `receives_doublefloat`, function `returns_doublefloat`, function `call_twou16s`, function `return_twou16s`, function `call_fiveu16s`, function `return_fiveu16s`, function `call_doubledouble`, function `return_doubledouble`, function `call_doublefloat`, function `return_doublefloat`, function `call_three32s`, function `return_three32s`, struct `TwoU16s`, struct `FiveU16s`, struct `DoubleDouble`, struct `DoubleFloat`.
- Notable operations exercised: `llvm.`.

## Control flow
- Exported/stable names anchor FileCheck labels to specific generated LLVM functions or globals.
- ABI-facing declarations or definitions exercise rustc lowering across foreign or explicit calling conventions.
- `CHECK-LABEL` regions define the expected instruction sequence or metadata around individual functions.

## Dependencies
- Uses `#![no_std]` and therefore depends mainly on `core` plus compiler-provided items.
- References `core` APIs directly.
- Compiletest target/needs gates restrict execution to builders with the required architecture, ABI, features, or runtime support.
- Rustc codegen flags deliberately control optimization, debug info, target features, linker model, or codegen units.

## Integration points
- Integrated through Rust compiletest as a `tests/codegen-llvm` case: rustc emits LLVM IR and FileCheck consumes the `// CHECK` annotations.
- The file contains 47 FileCheck assertion line(s), making comments an executable part of the test contract.
- Explicit crate type selection affects linkage, visibility, metadata emission, or symbol export behavior.
- Stable symbol names connect Rust items to expected LLVM labels and declarations.

## Risks
- The checks are sensitive to LLVM textual IR spelling, target ABI details, metadata numbering, and optimizer behavior; correct compiler changes may still require oracle updates.
- Unoptimized lowering expectations can be brittle because they observe rustc/LLVM before cleanup passes normalize IR.
- Optimized IR expectations can shift when LLVM changes combining, attribute inference, or dead-code elimination.
- Target gates must stay aligned with ABI assumptions in the `CHECK` lines to avoid unrelated builder failures.
- Unsafe and FFI constructs intentionally rely on exact ABI and validity assumptions.

## Test/build signals
- Compiletest metadata: add-minicore; revisions:aarch64 loongarch64 powerpc64 sparc64 x86_64; compile-flags: -Copt-level=3 -Cno-prepopulate-passes -Zlint-llvm-ir; [aarch64] compile-flags: --target aarch64-unknown-linux-gnu; [aarch64] needs-llvm-components: aarch64; [loongarch64] compile-flags: --target loongarch64-unknown-linux-gnu; [loongarch64] needs-llvm-components: loongarch; plus 6 more.
- Representative FileCheck signals: `@receives_twou16s`; `store [[ABI_TYPE]] [[ABI_VALUE]], ptr [[ABI_ALLOCA]], align [[ABI_ALIGN]]`; `call void @llvm.memcpy.{{.+}}(ptr align [[RUST_ALIGN]] [[RUST_ALLOCA]], ptr align [[ABI_ALIGN]] [[ABI_ALLOCA]]...`; `@returns_twou16s`; `@receives_fiveu16s`.
- Source size: 635 line(s); report generated for work item `group_007209` using only the listed source file.
