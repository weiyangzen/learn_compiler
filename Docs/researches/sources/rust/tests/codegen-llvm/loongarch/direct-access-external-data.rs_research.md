# Research: sources/rust/tests/codegen-llvm/loongarch/direct-access-external-data.rs

## Purpose

`sources/rust/tests/codegen-llvm/loongarch/direct-access-external-data.rs` is a Rust `codegen-llvm` test for LoongArch ABI and LLVM intrinsic codegen. Local comments add context: DEFAULT-NOT: dso_local PIE-NOT: dso_local It is driven by revisions `DEFAULT PIE DIRECT INDIRECT`; constraints `only-loongarch64`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "rlib"`, `feature(linkage)`. Declared items: `fn refer`. Checked LLVM symbols include `VAR`, `EXTERNAL`, `WEAK`. The test contains 18 FileCheck directives (CHECK: 3, DEFAULT-NOT: 3, PIE-NOT: 3, DIRECT-SAME: 3, INDIRECT-NOT: 3, CHECK-SAME: 3).

## Control Flow

The harness compiles exported or internal functions such as `refer`. Notable control-flow constructs or call sites include `unsafe`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments unstable feature gates: linkage

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. Target-specific ABI assumptions mean the file must stay aligned with platform data layouts and test constraints.

## Test and Build Signals

Harness directives: `only-loongarch64`; `revisions: DEFAULT PIE DIRECT INDIRECT`; `[DEFAULT] compile-flags: -C relocation-model=static`; `[PIE] compile-flags: -C relocation-model=pie`; `[DIRECT] compile-flags: -C relocation-model=pie -Z direct-access-external-data=yes`; `[INDIRECT] compile-flags: -C relocation-model=static -Z direct-access-external-data=no`. FileCheck validates 18 expected IR patterns; representative prefixes are `CHECK`, `DEFAULT-NOT`, `PIE-NOT`, `DIRECT-SAME`, `INDIRECT-NOT`, `CHECK-SAME`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
