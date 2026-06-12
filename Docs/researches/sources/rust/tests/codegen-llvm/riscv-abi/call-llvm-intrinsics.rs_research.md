# Research: sources/rust/tests/codegen-llvm/riscv-abi/call-llvm-intrinsics.rs

## Purpose
This source is a focused `codegen-llvm` test for RISC-V ABI lowering and calling convention details. The leading/source comments frame the expected behavior as: Ensure that we `call` LLVM intrinsics instead of trying to `invoke` them. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `sqrt`, `do_call`.
- Behavioral features exercised:
- uses `unsafe` blocks or unsafe attributes, so it exercises codegen paths where LLVM attributes must remain sound despite operations Rust cannot fully check.
- uses C ABI functions, binding the expected IR to target ABI classification rules.
- Export surface: 1 `pub` occurrence(s) and 0 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 2 function(s): `sqrt`, `do_call`.
- Unsafe blocks/attributes create the exact operations under test, such as raw pointer access, ABI-sensitive calls, sanitizer suppression, or naked assembly.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ add-minicore`
- `//@ compile-flags: -C no-prepopulate-passes`
- `//@ revisions: riscv32gc riscv64gc`
- `//@ [riscv32gc] compile-flags: --target riscv32gc-unknown-linux-gnu`
- `//@ [riscv32gc] needs-llvm-components: riscv`
- `//@ [riscv64gc] compile-flags: --target riscv64gc-unknown-linux-gnu`
- `//@ [riscv64gc] needs-llvm-components: riscv`
- Crate attributes:
- `#![feature(link_llvm_intrinsics)]`
- `#![feature(no_core, lang_items)]`
- `#![no_std]`
- `#![no_core]`
- `#![crate_type = "lib"]`
- Imports and external crates:
- `extern crate minicore;`
- `use minicore::*;`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 1 check/comment assertion line(s), covering: `call instruction shape`.

## Risks
- Target-specific expectations can fail when LLVM changes ABI spelling, object format directives, or default target features.

## Test/Build Signals
- Source size: 29 line(s).
- Test directives: 7 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: -C no-prepopulate-passes`
- `//@ [riscv32gc] compile-flags: --target riscv32gc-unknown-linux-gnu`
- `//@ [riscv64gc] compile-flags: --target riscv64gc-unknown-linux-gnu`
- Revision/target gating observed:
- `//@ revisions: riscv32gc riscv64gc`
- Availability gates observed:
- `//@ [riscv32gc] needs-llvm-components: riscv`
- `//@ [riscv64gc] needs-llvm-components: riscv`
- FileCheck/assertion comments: 1 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
