# Research: sources/rust/tests/codegen-llvm/indirect-bycopy-bymove-byval.rs

## Purpose

`sources/rust/tests/codegen-llvm/indirect-bycopy-bymove-byval.rs` is a Rust `codegen-llvm` test for Rust-to-LLVM codegen behavior covered by the `indirect-bycopy-bymove-byval` test. Local comments add context: ! Regression test for issue <https://github.com/rust-lang/rust/issues/155241>. ! Arguments passed indirectly via a hidden pointer must be copied to an alloca, It is driven by compile flags `-Cno-prepopulate-passes -Copt-level=3`; revisions `x64-linux i686-linux i686-windows`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`, `feature(stmt_expr_attributes, no_core)`, `expect(unused)`, `no_std`, `no_core`. Declared items: `struct Thing`, `fn normal`, `fn opaque`, `const VALUE`, `fn untupled`, `fn byval`, `fn opaque_byval`. Imports: `use minicore::*`. Checked LLVM symbols include `normal`, `llvm.memcpy`, `opaque`, `anon`, `untupled`, `byval`, `opaque_byval`. The test contains 19 FileCheck directives (CHECK: 13, CHECK-LABEL: 3, CHECK-NEXT: 3).

## Control Flow

The harness compiles exported or internal functions such as `normal`, `opaque`, `untupled`, `byval`, `opaque_byval`. Notable control-flow constructs or call sites include `for`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Cno-prepopulate-passes -Copt-level=3 unstable feature gates: stmt_expr_attributes, no_core imports: `use minicore::*`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR. High optimization settings make the assertions dependent on successful canonicalization and inlining choices. Debug-info metadata is version- and target-sensitive and can churn when LLVM metadata schemas change. Target-specific ABI assumptions mean the file must stay aligned with platform data layouts and test constraints.

## Test and Build Signals

Harness directives: `add-minicore`; `revisions: x64-linux i686-linux i686-windows`; `compile-flags: -Cno-prepopulate-passes -Copt-level=3`; `[x64-linux] compile-flags: --target x86_64-unknown-linux-gnu`; `[x64-linux] needs-llvm-components: x86`; `[i686-linux] compile-flags: --target i686-unknown-linux-gnu`; `[i686-linux] needs-llvm-components: x86`; `[i686-windows] compile-flags: --target i686-pc-windows-msvc`; `[i686-windows] needs-llvm-components: x86`. FileCheck validates 19 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
