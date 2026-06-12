# Research: sources/rust/tests/codegen-llvm/read-only-capture-opt.rs

## Purpose
This source is a focused `codegen-llvm` test for Rust LLVM codegen behavior for `read only capture opt`. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `test`.
- Codegen-relevant item attributes observed:
- `#[unsafe(no_mangle)]`
- Behavioral features exercised:
- uses `unsafe` blocks or unsafe attributes, so it exercises codegen paths where LLVM attributes must remain sound despite operations Rust cannot fully check.
- uses C ABI functions, binding the expected IR to target ABI classification rules.
- Export surface: 1 `pub` occurrence(s) and 0 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 1 function(s): `test`.
- Unsafe blocks/attributes create the exact operations under test, such as raw pointer access, ABI-sensitive calls, sanitizer suppression, or naked assembly.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ compile-flags: -C opt-level=3 -Z mir-opt-level=0`
- Crate attributes:
- `#![crate_type = "lib"]`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 2 check/comment assertion line(s), covering: `symbol labels`, `return instruction shape`.

## Risks
- The main maintenance risk is that FileCheck patterns may be either too strict for harmless LLVM formatting changes or too loose to catch a real regression.

## Test/Build Signals
- Source size: 17 line(s).
- Test directives: 1 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: -C opt-level=3 -Z mir-opt-level=0`
- FileCheck/assertion comments: 2 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
