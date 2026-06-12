# Research: sources/rust/tests/codegen-llvm/function-return.rs

## Purpose

`sources/rust/tests/codegen-llvm/function-return.rs` is a Rust `codegen-llvm` test for function return ABI attributes, scalar ranges, pointers, and aggregate return slots. Local comments add context: Test that the `fn_ret_thunk_extern` function attribute is (not) emitted when the `-Zfunction-return={keep,thunk-extern}` flag is (not) set. It is driven by compile flags `--target x86_64-unknown-linux-gnu`; revisions `unset keep thunk-extern keep-thunk-extern thunk-extern-keep`; constraints `needs-llvm-components: x86`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`, `feature(no_core, lang_items)`, `no_core`. Declared items: `fn foo`. Imports: `use minicore::*`. Checked LLVM symbols include `foo`. The test contains 1 FileCheck directives (CHECK: 1).

## Control Flow

The harness compiles exported or internal functions such as `foo`. The expected behavior is mostly expressed through signatures, attributes, and checked IR patterns. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: --target x86_64-unknown-linux-gnu unstable feature gates: no_core, lang_items imports: `use minicore::*`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. Debug-info metadata is version- and target-sensitive and can churn when LLVM metadata schemas change. Target-specific ABI assumptions mean the file must stay aligned with platform data layouts and test constraints.

## Test and Build Signals

Harness directives: `add-minicore`; `revisions: unset keep thunk-extern keep-thunk-extern thunk-extern-keep`; `needs-llvm-components: x86`; `compile-flags: --target x86_64-unknown-linux-gnu`; `[keep] compile-flags: -Zfunction-return=keep`; `[thunk-extern] compile-flags: -Zfunction-return=thunk-extern`; `[keep-thunk-extern] compile-flags: -Zfunction-return=keep -Zfunction-return=thunk-extern`; `[thunk-extern-keep] compile-flags: -Zfunction-return=thunk-extern -Zfunction-return=keep`. FileCheck validates 1 expected IR patterns; representative prefixes are `CHECK`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
