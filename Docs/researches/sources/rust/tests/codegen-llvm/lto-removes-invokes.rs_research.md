# Research: sources/rust/tests/codegen-llvm/lto-removes-invokes.rs

## Purpose

`sources/rust/tests/codegen-llvm/lto-removes-invokes.rs` is a Rust `codegen-llvm` test for Rust-to-LLVM codegen behavior covered by the `lto-removes-invokes` test. It is driven by compile flags `-C lto -C panic=abort -Copt-level=3`; constraints `no-prefer-dynamic`.

## Important APIs and Data Structures

Declared items: `fn main`, `fn foo`, `fn bar`. Checked LLVM symbols include `foo`, `bar`. The test contains 2 FileCheck directives (CHECK-LABEL: 1, CHECK: 1).

## Control Flow

The harness compiles exported or internal functions such as `main`, `foo`, `bar`. The expected behavior is mostly expressed through signatures, attributes, and checked IR patterns. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -C lto -C panic=abort -Copt-level=3

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It includes an entry-point path so host/runtime setup or whole-program instrumentation can be checked.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. High optimization settings make the assertions dependent on successful canonicalization and inlining choices.

## Test and Build Signals

Harness directives: `compile-flags: -C lto -C panic=abort -Copt-level=3`; `no-prefer-dynamic`. FileCheck validates 2 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
