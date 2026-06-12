# Research: sources/rust/tests/codegen-llvm/macos/x86_64-no-macosx-deployment-target.rs

## Purpose

`sources/rust/tests/codegen-llvm/macos/x86_64-no-macosx-deployment-target.rs` is a Rust `codegen-llvm` test for Mach-O/macOS target metadata and deployment target IR output. Local comments add context: Checks that we leave the target alone when MACOSX_DEPLOYMENT_TARGET is unset. See issue #60235. It is driven by compile flags `-Copt-level=3 --target=x86_64-apple-darwin --crate-type=rlib`; constraints `needs-llvm-components: x86`.

## Important APIs and Data Structures

Crate attributes: `feature(no_core, lang_items)`, `no_core`. Declared items: `struct Bool`, `fn structbool`. Imports: `use minicore::*`. The test contains 1 FileCheck directives (CHECK: 1).

## Control Flow

The harness compiles exported or internal functions such as `structbool`. The expected behavior is mostly expressed through signatures, attributes, and checked IR patterns. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Copt-level=3 --target=x86_64-apple-darwin --crate-type=rlib unstable feature gates: no_core, lang_items imports: `use minicore::*`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. High optimization settings make the assertions dependent on successful canonicalization and inlining choices. Target-specific ABI assumptions mean the file must stay aligned with platform data layouts and test constraints.

## Test and Build Signals

Harness directives: `add-minicore`; `compile-flags: -Copt-level=3 --target=x86_64-apple-darwin --crate-type=rlib`; `needs-llvm-components: x86`; `unset-rustc-env:MACOSX_DEPLOYMENT_TARGET`. FileCheck validates 1 expected IR patterns; representative prefixes are `CHECK`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
