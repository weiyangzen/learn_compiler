# Research: sources/rust/tests/codegen-llvm/naked-fn/min-function-alignment.rs

## Purpose
This source is a focused `codegen-llvm` test for `#[unsafe(naked)]` function lowering and inline assembly emission. The leading/source comments frame the expected behavior as: FIXME(#82232, #143834): temporarily renamed to mitigate `#[align]` nameres ambiguity functions without explicit alignment use the global minimum . Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `naked_no_explicit_align`, `naked_lower_align`, `naked_higher_align`, `no_explicit_align_cold`.
- Codegen-relevant item attributes observed:
- `#[no_mangle]`
- `#[unsafe(naked)]`
- `#[no_mangle]`
- `#[unsafe(naked)]`
- `#[no_mangle]`
- `#[unsafe(naked)]`
- `#[no_mangle]`
- `#[cold]`
- `#[unsafe(naked)]`
- Behavioral features exercised:
- uses `unsafe` blocks or unsafe attributes, so it exercises codegen paths where LLVM attributes must remain sound despite operations Rust cannot fully check.
- uses inline assembly, making the test sensitive to backend assembly syntax and target feature availability.
- uses `naked_asm!`, so prologue/epilogue suppression and section/alignment emission are central.
- uses C ABI functions, binding the expected IR to target ABI classification rules.
- exports stable symbol names for FileCheck matching.
- Export surface: 4 `pub` occurrence(s) and 4 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 4 function(s): `naked_no_explicit_align`, `naked_lower_align`, `naked_higher_align`, `no_explicit_align_cold`.
- Unsafe blocks/attributes create the exact operations under test, such as raw pointer access, ABI-sensitive calls, sanitizer suppression, or naked assembly.
- For naked functions, control transfers directly through the listed assembly instructions rather than compiler-generated prologue/epilogue code.

## Dependencies
- Compiletest directives and target constraints:
- `//@ compile-flags: -C no-prepopulate-passes -Copt-level=0 -Zmin-function-alignment=16`
- `//@ needs-asm-support`
- `//@ needs-asm-mnemonic: ret`
- `//@ ignore-wasm32 aligning functions is not currently supported on wasm (#143368)`
- Crate attributes:
- `#![feature(rustc_attrs)]`
- `#![feature(fn_align)]`
- `#![crate_type = "lib"]`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 4 check/comment assertion line(s), covering: `assembly alignment`.

## Risks
- Target-specific expectations can fail when LLVM changes ABI spelling, object format directives, or default target features.
- Naked-function tests are sensitive to assembly syntax, symbol decoration, section splitting, and exact alignment directives.

## Test/Build Signals
- Source size: 47 line(s).
- Test directives: 4 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: -C no-prepopulate-passes -Copt-level=0 -Zmin-function-alignment=16`
- Availability gates observed:
- `//@ needs-asm-support`
- `//@ needs-asm-mnemonic: ret`
- `//@ ignore-wasm32 aligning functions is not currently supported on wasm (#143368)`
- FileCheck/assertion comments: 4 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
