# Research: sources/rust/tests/codegen-llvm/intrinsics/nontemporal.rs

## Purpose

`sources/rust/tests/codegen-llvm/intrinsics/nontemporal.rs` is a Rust `codegen-llvm` test for lowering of Rust/core intrinsics into LLVM IR and optimizer-visible attributes. Local comments add context: Ensure that we *do* emit the `!nontemporal` flag on architectures where it is well-behaved, but do *not* emit it on architectures where it is ill-behaved. It is driven by compile flags `-Copt-level=3`; revisions `with_nontemporal without_nontemporal`.

## Important APIs and Data Structures

Crate attributes: `feature(no_core, lang_items, intrinsics)`, `no_core`, `crate_type = "lib"`. Declared items: `fn nontemporal_store`, `fn a`. Imports: `use minicore::*`. Checked LLVM symbols include `a`. The test contains 1 FileCheck directives (CHECK-LABEL: 1).

## Control Flow

The harness compiles exported or internal functions such as `nontemporal_store`, `a`. Notable control-flow constructs or call sites include `unsafe`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Copt-level=3 unstable feature gates: no_core, lang_items, intrinsics imports: `use minicore::*`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point. It also documents the contract between Rust intrinsic calls and LLVM operations or attributes.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. High optimization settings make the assertions dependent on successful canonicalization and inlining choices. Debug-info metadata is version- and target-sensitive and can churn when LLVM metadata schemas change. Target-specific ABI assumptions mean the file must stay aligned with platform data layouts and test constraints.

## Test and Build Signals

Harness directives: `add-minicore`; `compile-flags: -Copt-level=3`; `revisions: with_nontemporal without_nontemporal`; `[with_nontemporal] compile-flags: --target aarch64-unknown-linux-gnu`; `[with_nontemporal] needs-llvm-components: aarch64`; `[without_nontemporal] compile-flags: --target x86_64-unknown-linux-gnu`; `[without_nontemporal] needs-llvm-components: x86`. FileCheck validates 1 expected IR patterns; representative prefixes are `CHECK-LABEL`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
