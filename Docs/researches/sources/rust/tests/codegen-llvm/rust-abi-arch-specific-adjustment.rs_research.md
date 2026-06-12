# Research: sources/rust/tests/codegen-llvm/rust-abi-arch-specific-adjustment.rs

## Purpose
This source is a focused `codegen-llvm` test for Rust LLVM codegen behavior for `rust abi arch specific adjustment`. The leading/source comments frame the expected behavior as: ignore-tidy-linelength. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `arg_attr_u8`, `arg_attr_u16`, `arg_attr_u32`, `arg_attr_u64`, `arg_attr_u128`, `arg_attr_i8`, `arg_attr_i16`, `arg_attr_i32`, `arg_attr_i64`, `arg_attr_i128`, `arg_attr_bool`, `arg_attr_char`, `arg_attr_f32`, `arg_attr_f64`.
- Codegen-relevant item attributes observed:
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- Behavioral features exercised:
- exports stable symbol names for FileCheck matching.
- Export surface: 14 `pub` occurrence(s) and 14 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 14 function(s): `arg_attr_u8`, `arg_attr_u16`, `arg_attr_u32`, `arg_attr_u64`, `arg_attr_u128`, `arg_attr_i8`, `arg_attr_i16`, `arg_attr_i32`, `arg_attr_i64`, `arg_attr_i128`, `arg_attr_bool`, `arg_attr_char`, `arg_attr_f32`, `arg_attr_f64`.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ add-minicore`
- `//@ compile-flags: -Copt-level=3 -C no-prepopulate-passes`
- `//@ revisions: riscv64 loongarch64`
- `//@[riscv64] compile-flags: --target riscv64gc-unknown-linux-gnu`
- `//@[riscv64] needs-llvm-components: riscv`
- `//@[loongarch64] compile-flags: --target loongarch64-unknown-linux-gnu`
- `//@[loongarch64] needs-llvm-components: loongarch`
- Crate attributes:
- `#![crate_type = "lib"]`
- `#![feature(no_core)]`
- `#![no_core]`
- Imports and external crates:
- `extern crate minicore;`
- `use minicore::*;`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 28 check/comment assertion line(s), covering: `defined-value attributes`.

## Risks
- Target-specific expectations can fail when LLVM changes ABI spelling, object format directives, or default target features.
- Attribute checks encode subtle validity constraints; over-emitting an attribute can become unsound even if the IR still compiles.

## Test/Build Signals
- Source size: 115 line(s).
- Test directives: 7 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: -Copt-level=3 -C no-prepopulate-passes`
- `//@[riscv64] compile-flags: --target riscv64gc-unknown-linux-gnu`
- `//@[loongarch64] compile-flags: --target loongarch64-unknown-linux-gnu`
- Revision/target gating observed:
- `//@ revisions: riscv64 loongarch64`
- `//@[riscv64] compile-flags: --target riscv64gc-unknown-linux-gnu`
- `//@[riscv64] needs-llvm-components: riscv`
- `//@[loongarch64] compile-flags: --target loongarch64-unknown-linux-gnu`
- `//@[loongarch64] needs-llvm-components: loongarch`
- Availability gates observed:
- `//@[riscv64] needs-llvm-components: riscv`
- `//@[loongarch64] needs-llvm-components: loongarch`
- FileCheck/assertion comments: 28 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
