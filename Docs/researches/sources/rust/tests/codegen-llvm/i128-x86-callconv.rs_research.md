# Research: sources/rust/tests/codegen-llvm/i128-x86-callconv.rs

## Purpose

`sources/rust/tests/codegen-llvm/i128-x86-callconv.rs` is a Rust `codegen-llvm` test for 128-bit integer ABI alignment and call-convention lowering. Local comments add context: ! Verify that Rust implements the expected calling convention for `i128`/`u128`. Eliminate intermediate instructions during `nop` tests It is driven by compile flags `-Copt-level=1`; revisions `MSVC MINGW softfloat`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`, `no_std`, `no_core`, `feature(no_core, lang_items)`. Declared items: `fn extern_call`, `fn extern_ret`, `fn pass`, `fn ret`, `fn forward`, `struct RetAggregate`, `fn ret_aggregate`. Checked LLVM symbols include `pass`, `extern_call`, `ret`, `forward`, `ret_aggregate`. The test contains 17 FileCheck directives (CHECK: 8, CHECK-LABEL: 3, CHECK-SAME: 2, WIN-SAME: 2, WIN-LABEL: 1, WIN-NEXT: 1).

## Control Flow

The harness compiles exported or internal functions such as `extern_call`, `extern_ret`, `pass`, `ret`, `forward`, `ret_aggregate`. Notable control-flow constructs or call sites include `for`, `unsafe`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Copt-level=1 unstable feature gates: no_core, lang_items

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. Debug-info metadata is version- and target-sensitive and can churn when LLVM metadata schemas change. Target-specific ABI assumptions mean the file must stay aligned with platform data layouts and test constraints.

## Test and Build Signals

Harness directives: `compile-flags: -Copt-level=1`; `add-minicore`; `revisions: MSVC MINGW softfloat`; `[MSVC] needs-llvm-components: x86`; `[MSVC] compile-flags: --target x86_64-pc-windows-msvc`; `[MSVC] filecheck-flags: --check-prefix=WIN`; `[MINGW] needs-llvm-components: x86`; `[MINGW] compile-flags: --target x86_64-pc-windows-gnu`; `[MINGW] filecheck-flags: --check-prefix=WIN`; `[softfloat] needs-llvm-components: x86`; `[softfloat] compile-flags: --target x86_64-unknown-uefi`. FileCheck validates 17 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK-SAME`, `CHECK`, `WIN-LABEL`, `WIN-SAME`, `WIN-NEXT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
