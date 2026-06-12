# Research: sources/rust/tests/codegen-llvm/riscv-abi/riscv64-lp64-lp64f-lp64d-abi.rs

## Purpose
This source is a focused `codegen-llvm` test for RISC-V ABI lowering and calling convention details. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `f_void`, `f_scalar_0`, `f_scalar_1`, `f_scalar_2`, `f_scalar_3`, `f_scalar_4`, `f_fp_scalar_1`, `f_fp_scalar_2`, `Empty`, `f_agg_empty_struct`, `Tiny`, `f_agg_tiny`, `f_agg_tiny_ret`, `Small`, `f_agg_small`, `f_agg_small_ret`, `SmallAligned`, `f_agg_small_aligned`, `Large`, `f_agg_large`, `f_agg_large_ret`, `f_scalar_stack_1`; plus 3 more.
- Data/type definitions: `Empty`, `Tiny`, `Small`, `SmallAligned`, `Large`.
- Codegen-relevant item attributes observed:
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[repr(C)]`
- `#[no_mangle]`
- `#[repr(C)]`
- `#[no_mangle]`
- Behavioral features exercised:
- uses `unsafe` blocks or unsafe attributes, so it exercises codegen paths where LLVM attributes must remain sound despite operations Rust cannot fully check.
- uses C ABI functions, binding the expected IR to target ABI classification rules.
- exports stable symbol names for FileCheck matching.
- Export surface: 24 `pub` occurrence(s) and 19 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 20 function(s): `f_void`, `f_scalar_0`, `f_scalar_1`, `f_scalar_2`, `f_scalar_3`, `f_scalar_4`, `f_fp_scalar_1`, `f_fp_scalar_2`, `f_agg_empty_struct`, `f_agg_tiny`, `f_agg_tiny_ret`, `f_agg_small`, `f_agg_small_ret`, `f_agg_small_aligned`; plus 6 more.
- Unsafe blocks/attributes create the exact operations under test, such as raw pointer access, ABI-sensitive calls, sanitizer suppression, or naked assembly.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ add-minicore`
- `//@ compile-flags: --target riscv64gc-unknown-linux-gnu -Copt-level=3 -C no-prepopulate-passes -C panic=abort`
- `//@ needs-llvm-components: riscv`
- Crate attributes:
- `#![crate_type = "lib"]`
- `#![no_core]`
- `#![feature(no_core, lang_items)]`
- `#![allow(improper_ctypes)]`
- Imports and external crates:
- `extern crate minicore;`
- `use minicore::*;`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 20 check/comment assertion line(s), covering: `defined-value attributes`, `call instruction shape`, `return instruction shape`.

## Risks
- Target-specific expectations can fail when LLVM changes ABI spelling, object format directives, or default target features.
- Attribute checks encode subtle validity constraints; over-emitting an attribute can become unsound even if the IR still compiles.

## Test/Build Signals
- Source size: 176 line(s).
- Test directives: 3 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: --target riscv64gc-unknown-linux-gnu -Copt-level=3 -C no-prepopulate-passes -C panic=abort`
- Availability gates observed:
- `//@ needs-llvm-components: riscv`
- FileCheck/assertion comments: 20 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
