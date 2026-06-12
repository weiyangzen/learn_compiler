# Research: sources/rust/tests/codegen-llvm/move-before-nocapture-ref-arg.rs

## Purpose
This source is a focused `codegen-llvm` test for Rust LLVM codegen behavior for `move before nocapture ref arg`. The leading/source comments frame the expected behavior as: Verify that move before the call of the function with noalias, nocapture, readonly. #107436. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `ThreeSlices`, `sum_slices`, `sum`.
- Data/type definitions: `ThreeSlices`.
- Codegen-relevant item attributes observed:
- `#[repr(C)]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[inline(never)]`
- Behavioral features exercised:
- exports stable symbol names for FileCheck matching.
- Export surface: 3 `pub` occurrence(s) and 2 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 2 function(s): `sum_slices`, `sum`.

## Dependencies
- Compiletest directives and target constraints:
- `//@ compile-flags: -Copt-level=3`
- Crate attributes:
- `#![crate_type = "lib"]`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 1 check/comment assertion line(s), covering: `negative assertions`.

## Risks
- Negative FileCheck assertions are brittle around optimizer scheduling and incidental IR emitted between neighboring positive checks.
- Attribute checks encode subtle validity constraints; over-emitting an attribute can become unsound even if the IR still compiles.

## Test/Build Signals
- Source size: 21 line(s).
- Test directives: 1 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: -Copt-level=3`
- FileCheck/assertion comments: 1 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
