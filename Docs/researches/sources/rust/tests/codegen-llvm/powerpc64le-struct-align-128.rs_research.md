# Research: sources/rust/tests/codegen-llvm/powerpc64le-struct-align-128.rs

## Purpose
This source is a focused `codegen-llvm` test for Rust LLVM codegen behavior for `powerpc64le struct align 128`. The leading/source comments frame the expected behavior as: Test that structs aligned to 128 bits are passed with the correct ABI on powerpc64le. This is similar to aarch64-struct-align-128.rs, but for ppc. It's important that this produces [1 x i128]  rather than just i128!. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `Align8`, `Transparent8`, `Wrapped8`, `test_8`, `Align16`, `Transparent16`, `Wrapped16`, `test_16`, `Align32`, `Transparent32`, `Wrapped32`, `test_32`, `main`.
- Data/type definitions: `Align8`, `Transparent8`, `Wrapped8`, `Align16`, `Transparent16`, `Wrapped16`, `Align32`, `Transparent32`, `Wrapped32`.
- Codegen-relevant item attributes observed:
- `#[repr(C)]`
- `#[repr(transparent)]`
- `#[repr(C)]`
- `#[repr(C)]`
- `#[repr(align(16))]`
- `#[repr(transparent)]`
- `#[repr(C)]`
- `#[repr(C)]`
- `#[repr(align(32))]`
- `#[repr(transparent)]`
- `#[repr(C)]`
- Behavioral features exercised:
- uses `unsafe` blocks or unsafe attributes, so it exercises codegen paths where LLVM attributes must remain sound despite operations Rust cannot fully check.
- uses C ABI functions, binding the expected IR to target ABI classification rules.
- uses transparent wrappers whose ABI should match their single non-ZST field.
- Export surface: 19 `pub` occurrence(s) and 0 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 4 function(s): `test_8`, `test_16`, `test_32`, `main`.
- Control flow includes Rust branch or pattern constructs that are lowered into LLVM blocks and are checked through the surrounding IR expectations.
- Unsafe blocks/attributes create the exact operations under test, such as raw pointer access, ABI-sensitive calls, sanitizer suppression, or naked assembly.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ add-minicore`
- `//@ compile-flags: --target powerpc64le-unknown-linux-gnu`
- `//@ needs-llvm-components: powerpc`
- Crate attributes:
- `#![feature(no_core, lang_items)]`
- `#![crate_type = "lib"]`
- `#![no_core]`
- Imports and external crates:
- `extern crate minicore;`
- `use minicore::*;`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface is minimal or inherited; the file still contributes compile/build coverage through its directives and definitions.

## Risks
- Target-specific expectations can fail when LLVM changes ABI spelling, object format directives, or default target features.
- Transparent representation checks are ABI-sensitive and can differ for aggregates, ZST fields, vector types, and platform calling conventions.

## Test/Build Signals
- Source size: 96 line(s).
- Test directives: 3 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: --target powerpc64le-unknown-linux-gnu`
- Availability gates observed:
- `//@ needs-llvm-components: powerpc`
- FileCheck/assertion comments: 3 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
