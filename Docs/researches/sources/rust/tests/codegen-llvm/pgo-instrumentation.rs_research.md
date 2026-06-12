# Research: sources/rust/tests/codegen-llvm/pgo-instrumentation.rs

## Purpose
This source is a focused `codegen-llvm` test for PGO instrumentation and counter handling. The leading/source comments frame the expected behavior as: Test that `-Cprofile-generate` creates expected instrumentation artifacts in LLVM IR. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `some_function`, `some_other_function`.
- Codegen-relevant item attributes observed:
- `#[inline(never)]`
- Export surface: 1 `pub` occurrence(s) and 0 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 2 function(s): `some_function`, `some_other_function`.

## Dependencies
- Compiletest directives and target constraints:
- `//@ compile-flags: -Zno-profiler-runtime`
- `//@ compile-flags: -Cprofile-generate -Ccodegen-units=1`
- Crate attributes:
- `#![crate_type = "lib"]`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface is minimal or inherited; the file still contributes compile/build coverage through its directives and definitions.

## Risks
- The main maintenance risk is that FileCheck patterns may be either too strict for harmless LLVM formatting changes or too loose to catch a real regression.

## Test/Build Signals
- Source size: 20 line(s).
- Test directives: 2 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: -Zno-profiler-runtime`
- `//@ compile-flags: -Cprofile-generate -Ccodegen-units=1`
- FileCheck/assertion comments: 6 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
