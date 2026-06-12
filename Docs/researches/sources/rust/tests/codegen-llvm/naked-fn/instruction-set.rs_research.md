# Research: sources/rust/tests/codegen-llvm/naked-fn/instruction-set.rs

## Purpose
This source is a focused `codegen-llvm` test for `#[unsafe(naked)]` function lowering and inline assembly emission. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `test_unspecified`, `test_thumb`, `test_arm`.
- Codegen-relevant item attributes observed:
- `#[no_mangle]`
- `#[unsafe(naked)]`
- `#[no_mangle]`
- `#[unsafe(naked)]`
- `#[no_mangle]`
- `#[unsafe(naked)]`
- Behavioral features exercised:
- uses `unsafe` blocks or unsafe attributes, so it exercises codegen paths where LLVM attributes must remain sound despite operations Rust cannot fully check.
- uses inline assembly, making the test sensitive to backend assembly syntax and target feature availability.
- uses `naked_asm!`, so prologue/epilogue suppression and section/alignment emission are central.
- uses C ABI functions, binding the expected IR to target ABI classification rules.
- exports stable symbol names for FileCheck matching.
- Export surface: 0 `pub` occurrence(s) and 3 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 3 function(s): `test_unspecified`, `test_thumb`, `test_arm`.
- Unsafe blocks/attributes create the exact operations under test, such as raw pointer access, ABI-sensitive calls, sanitizer suppression, or naked assembly.
- For naked functions, control transfers directly through the listed assembly instructions rather than compiler-generated prologue/epilogue code.

## Dependencies
- Compiletest directives and target constraints:
- `//@ add-minicore`
- `//@ revisions: arm-mode thumb-mode`
- `//@ [arm-mode] compile-flags: --target armv5te-none-eabi`
- `//@ [thumb-mode] compile-flags: --target thumbv5te-none-eabi`
- `//@ [arm-mode] needs-llvm-components: arm`
- `//@ [thumb-mode] needs-llvm-components: arm`
- Crate attributes:
- `#![crate_type = "lib"]`
- `#![feature(no_core, lang_items, rustc_attrs)]`
- `#![no_core]`
- Imports and external crates:
- `extern crate minicore;`
- `use minicore::*;`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 20 check/comment assertion line(s), covering: `symbol labels`.

## Risks
- Target-specific expectations can fail when LLVM changes ABI spelling, object format directives, or default target features.
- Naked-function tests are sensitive to assembly syntax, symbol decoration, section splitting, and exact alignment directives.

## Test/Build Signals
- Source size: 53 line(s).
- Test directives: 6 `//@` directive line(s).
- Compile flags observed:
- `//@ [arm-mode] compile-flags: --target armv5te-none-eabi`
- `//@ [thumb-mode] compile-flags: --target thumbv5te-none-eabi`
- Revision/target gating observed:
- `//@ revisions: arm-mode thumb-mode`
- Availability gates observed:
- `//@ [arm-mode] needs-llvm-components: arm`
- `//@ [thumb-mode] needs-llvm-components: arm`
- FileCheck/assertion comments: 20 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
