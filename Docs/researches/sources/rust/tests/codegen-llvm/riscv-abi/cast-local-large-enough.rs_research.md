# Research: sources/rust/tests/codegen-llvm/riscv-abi/cast-local-large-enough.rs

## Purpose
This source is a focused `codegen-llvm` test for RISC-V ABI lowering and calling convention details. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `Aligned`, `AlignedPair`, `read_aligned`, `read_aligned_pair`.
- Data/type definitions: `Aligned`, `AlignedPair`.
- Codegen-relevant item attributes observed:
- `#[repr(C, align(64))]`
- `#[repr(C, align(64))]`
- `#[unsafe(no_mangle)]`
- `#[unsafe(no_mangle)]`
- Behavioral features exercised:
- uses `unsafe` blocks or unsafe attributes, so it exercises codegen paths where LLVM attributes must remain sound despite operations Rust cannot fully check.
- uses C ABI functions, binding the expected IR to target ABI classification rules.
- Export surface: 2 `pub` occurrence(s) and 0 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 2 function(s): `read_aligned`, `read_aligned_pair`.
- Control flow includes Rust branch or pattern constructs that are lowered into LLVM blocks and are checked through the surrounding IR expectations.
- Unsafe blocks/attributes create the exact operations under test, such as raw pointer access, ABI-sensitive calls, sanitizer suppression, or naked assembly.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ add-minicore`
- `//@ compile-flags: -Copt-level=0 -Cdebuginfo=0 --target riscv64gc-unknown-linux-gnu`
- `//@ needs-llvm-components: riscv`
- Crate attributes:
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
- FileCheck surface includes 14 check/comment assertion line(s), covering: `symbol labels`, `stack allocation absence/presence`, `call instruction shape`, `return instruction shape`, `load lowering`, `pointer arithmetic`.

## Risks
- Target-specific expectations can fail when LLVM changes ABI spelling, object format directives, or default target features.

## Test/Build Signals
- Source size: 44 line(s).
- Test directives: 3 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: -Copt-level=0 -Cdebuginfo=0 --target riscv64gc-unknown-linux-gnu`
- Availability gates observed:
- `//@ needs-llvm-components: riscv`
- FileCheck/assertion comments: 14 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
