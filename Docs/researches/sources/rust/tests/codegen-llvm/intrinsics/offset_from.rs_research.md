# Research: sources/rust/tests/codegen-llvm/intrinsics/offset_from.rs

## Purpose

`sources/rust/tests/codegen-llvm/intrinsics/offset_from.rs` is a Rust `codegen-llvm` test for lowering of Rust/core intrinsics into LLVM IR and optimizer-visible attributes. Local comments add context: ! Basic optimizations are enabled because otherwise `x86_64-gnu-nopt` had an alloca. ! Uses a type with non-power-of-two size to avoid normalizations to shifts. It is driven by compile flags `-C opt-level=1`; constraints `only-64bit (because we're using [ui]size)`.

## Important APIs and Data Structures

Crate attributes: `crate_type = "lib"`, `feature(core_intrinsics)`. Declared items: `type RGB`, `fn offset_from_odd_size`, `fn offset_from_unsigned_odd_size`. Imports: `use std::intrinsics::*`. Checked LLVM symbols include `offset_from_odd_size`, `offset_from_unsigned_odd_size`. The test contains 14 FileCheck directives (CHECK-NEXT: 10, CHECK-LABEL: 2, CHECK: 2).

## Control Flow

The harness compiles exported or internal functions such as `offset_from_odd_size`, `offset_from_unsigned_odd_size`. Notable control-flow constructs or call sites include `unsafe`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -C opt-level=1 unstable feature gates: core_intrinsics imports: `use std::intrinsics::*` compiler intrinsic declarations from `core`/`std`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It is compiled as a library-style fixture so exported functions and attributes can be inspected without a normal binary entry point. It also documents the contract between Rust intrinsic calls and LLVM operations or attributes.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. Debug-info metadata is version- and target-sensitive and can churn when LLVM metadata schemas change. Target-specific ABI assumptions mean the file must stay aligned with platform data layouts and test constraints.

## Test and Build Signals

Harness directives: `compile-flags: -C opt-level=1`; `only-64bit (because we're using [ui]size)`. FileCheck validates 14 expected IR patterns; representative prefixes are `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
