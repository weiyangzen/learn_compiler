# Research: sources/rust/tests/codegen-llvm/pgo-counter-bias.rs

## Purpose
This source is a focused `codegen-llvm` test for PGO instrumentation and counter handling. The leading/source comments frame the expected behavior as: Test that __llvm_profile_counter_bias does not get internalized by lto. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `main`.
- Export surface: 1 `pub` occurrence(s) and 0 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 1 function(s): `main`.

## Dependencies
- Compiletest directives and target constraints:
- `//@ ignore-apple -runtime-counter-relocation not honored on Mach-O`
- `//@ compile-flags: -Cprofile-generate -Cllvm-args=-runtime-counter-relocation -Clto=fat`
- `//@ compile-flags: -Zno-profiler-runtime`
- `//@ no-prefer-dynamic`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface is minimal or inherited; the file still contributes compile/build coverage through its directives and definitions.

## Risks
- Target-specific expectations can fail when LLVM changes ABI spelling, object format directives, or default target features.

## Test/Build Signals
- Source size: 10 line(s).
- Test directives: 4 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: -Cprofile-generate -Cllvm-args=-runtime-counter-relocation -Clto=fat`
- `//@ compile-flags: -Zno-profiler-runtime`
- Availability gates observed:
- `//@ ignore-apple -runtime-counter-relocation not honored on Mach-O`
- FileCheck/assertion comments: 1 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
