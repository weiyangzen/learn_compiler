# Research: sources/rust/tests/codegen-llvm/frame-pointer.rs

## Purpose

`sources/rust/tests/codegen-llvm/frame-pointer.rs` is a Rust `codegen-llvm` test for frame pointer codegen under target and compiler option combinations. Local comments add context: x64-linux-NOT: {{.*}}"frame-pointer"{{.*}} x64-apple-SAME: {{.*}}"frame-pointer"="all" It is driven by compile flags `--crate-type=rlib -Copt-level=0`; revisions `aarch64-apple aarch64-linux force x64-apple x64-linux`.

## Important APIs and Data Structures

Crate attributes: `feature(no_core, lang_items)`, `no_core`. Declared items: `fn peach`. Imports: `use minicore::*`. Checked LLVM symbols include `peach`. The test contains 3 FileCheck directives (CHECK: 2, CHECK-SAME: 1).

## Control Flow

The harness compiles exported or internal functions such as `peach`. The expected behavior is mostly expressed through signatures, attributes, and checked IR patterns. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: --crate-type=rlib -Copt-level=0 unstable feature gates: no_core, lang_items imports: `use minicore::*`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR. Debug-info metadata is version- and target-sensitive and can churn when LLVM metadata schemas change. Target-specific ABI assumptions mean the file must stay aligned with platform data layouts and test constraints.

## Test and Build Signals

Harness directives: `add-minicore`; `compile-flags: --crate-type=rlib -Copt-level=0`; `revisions: aarch64-apple aarch64-linux force x64-apple x64-linux`; `[aarch64-apple] needs-llvm-components: aarch64`; `[aarch64-apple] compile-flags: --target=aarch64-apple-darwin`; `[aarch64-linux] needs-llvm-components: aarch64`; `[aarch64-linux] compile-flags: --target=aarch64-unknown-linux-gnu`; `[force] needs-llvm-components: x86`; `[force] compile-flags: --target=x86_64-unknown-linux-gnu -Cforce-frame-pointers=yes`; `[x64-apple] needs-llvm-components: x86`; `[x64-apple] compile-flags: --target=x86_64-apple-darwin`; `[x64-linux] needs-llvm-components: x86`; plus 1 more. FileCheck validates 3 expected IR patterns; representative prefixes are `CHECK`, `CHECK-SAME`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
