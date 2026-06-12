# Research: sources/rust/tests/codegen-llvm/ptr-arithmetic.rs

## Purpose
This source is a focused `codegen-llvm` test for Rust LLVM codegen behavior for `ptr arithmetic`. The leading/source comments frame the expected behavior as: Ensure we tell LLVM that the negation in `sub` can't overflow. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `i32_add`, `i32_sub`, `i32_offset`.
- Codegen-relevant item attributes observed:
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- Behavioral features exercised:
- uses `unsafe` blocks or unsafe attributes, so it exercises codegen paths where LLVM attributes must remain sound despite operations Rust cannot fully check.
- exports stable symbol names for FileCheck matching.
- Export surface: 3 `pub` occurrence(s) and 3 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 3 function(s): `i32_add`, `i32_sub`, `i32_offset`.
- Unsafe blocks/attributes create the exact operations under test, such as raw pointer access, ABI-sensitive calls, sanitizer suppression, or naked assembly.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ compile-flags: -Copt-level=3 -Z merge-functions=disabled`
- Crate attributes:
- `#![crate_type = "lib"]`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 13 check/comment assertion line(s), covering: `symbol labels`, `signature continuations`, `defined-value attributes`, `return instruction shape`, `pointer arithmetic`.

## Risks
- Attribute checks encode subtle validity constraints; over-emitting an attribute can become unsound even if the IR still compiles.

## Test/Build Signals
- Source size: 33 line(s).
- Test directives: 1 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: -Copt-level=3 -Z merge-functions=disabled`
- FileCheck/assertion comments: 13 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
