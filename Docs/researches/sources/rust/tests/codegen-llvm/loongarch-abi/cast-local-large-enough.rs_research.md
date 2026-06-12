# Research: sources/rust/tests/codegen-llvm/loongarch-abi/cast-local-large-enough.rs

## Purpose

`sources/rust/tests/codegen-llvm/loongarch-abi/cast-local-large-enough.rs` is a Rust `codegen-llvm` test for LoongArch ABI and LLVM intrinsic codegen. It is driven by compile flags `-Copt-level=0 -Cdebuginfo=0 --target loongarch64-unknown-linux-gnu`; constraints `needs-llvm-components: loongarch`.

## Important APIs and Data Structures

Crate attributes: `feature(no_core, lang_items)`, `no_std`, `no_core`, `crate_type = "lib"`. Declared items: `struct Aligned`, `struct AlignedPair`, `fn read_aligned`, `fn read_aligned_pair`. Imports: `use minicore::*`. Checked LLVM symbols include `read_aligned`, `llvm.memcpy.p0.p0.i64`, `read_aligned_pair`. The test contains 14 FileCheck directives (CHECK-NEXT: 10, CHECK-LABEL: 2, CHECK: 2).

## Control Flow

The harness compiles exported or internal functions such as `read_aligned`, `read_aligned_pair`. Notable control-flow constructs or call sites include `for`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Copt-level=0 -Cdebuginfo=0 --target loongarch64-unknown-linux-gnu unstable feature gates: no_core, lang_items imports: `use minicore::*`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR. Debug-info metadata is version- and target-sensitive and can churn when LLVM metadata schemas change. Target-specific ABI assumptions mean the file must stay aligned with platform data layouts and test constraints.

## Test and Build Signals

Harness directives: `add-minicore`; `compile-flags: -Copt-level=0 -Cdebuginfo=0 --target loongarch64-unknown-linux-gnu`; `needs-llvm-components: loongarch`. FileCheck validates 14 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
