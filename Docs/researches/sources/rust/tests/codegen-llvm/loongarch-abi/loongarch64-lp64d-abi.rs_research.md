# Research: sources/rust/tests/codegen-llvm/loongarch-abi/loongarch64-lp64d-abi.rs

## Purpose

`sources/rust/tests/codegen-llvm/loongarch-abi/loongarch64-lp64d-abi.rs` is a Rust `codegen-llvm` test for LoongArch ABI and LLVM intrinsic codegen. It is driven by compile flags `-Copt-level=3 -C no-prepopulate-passes --target loongarch64-unknown-linux-gnu`; constraints `needs-llvm-components: loongarch`.

## Important APIs and Data Structures

Crate attributes: `feature(no_core, lang_items)`, `crate_type = "lib"`, `no_std`, `no_core`. Declared items: `fn f_fpr_tracking`, `struct Double`, `struct DoubleDouble`, `struct DoubleFloat`, `fn f_double_s_arg`, `fn f_ret_double_s`, `fn f_double_double_s_arg`, `fn f_ret_double_double_s`, `fn f_double_float_s_arg`, `fn f_ret_double_float_s`, `fn f_double_double_s_arg_insufficient_fprs`, `struct DoubleInt8`, `struct DoubleUInt8`, `struct DoubleInt32`, `struct DoubleInt64`, `fn f_double_int8_s_arg`, `fn f_ret_double_int8_s`, `fn f_double_int32_s_arg`, plus 30 more. Imports: `use minicore::*`. Checked LLVM symbols include `f_fpr_tracking`, `f_double_s_arg`, `f_ret_double_s`, `f_double_double_s_arg`, `f_ret_double_double_s`, `f_double_float_s_arg`, `f_ret_double_float_s`, `f_double_double_s_arg_insufficient_fprs`, `f_double_int8_s_arg`, `f_ret_double_int8_s`, `f_double_int32_s_arg`, `f_ret_double_int32_s`, `f_double_uint8_s_arg`, `f_ret_double_uint8_s`, plus 18 more. The test contains 32 FileCheck directives (CHECK: 32).

## Control Flow

The harness compiles exported or internal functions such as `f_fpr_tracking`, `f_double_s_arg`, `f_ret_double_s`, `f_double_double_s_arg`, `f_ret_double_double_s`, `f_double_float_s_arg`, `f_ret_double_float_s`, `f_double_double_s_arg_insufficient_fprs`, `f_double_int8_s_arg`, `f_ret_double_int8_s`, plus 22 more. Notable control-flow constructs or call sites include `unsafe`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Copt-level=3 -C no-prepopulate-passes --target loongarch64-unknown-linux-gnu unstable feature gates: no_core, lang_items imports: `use minicore::*`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR. High optimization settings make the assertions dependent on successful canonicalization and inlining choices. Debug-info metadata is version- and target-sensitive and can churn when LLVM metadata schemas change. Target-specific ABI assumptions mean the file must stay aligned with platform data layouts and test constraints.

## Test and Build Signals

Harness directives: `add-minicore`; `compile-flags: -Copt-level=3 -C no-prepopulate-passes --target loongarch64-unknown-linux-gnu`; `needs-llvm-components: loongarch`. FileCheck validates 32 expected IR patterns; representative prefixes are `CHECK`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
