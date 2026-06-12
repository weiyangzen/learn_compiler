# Research: sources/rust/tests/codegen-llvm/option-niche-unfixed/option-nonzero-eq.rs

## Purpose
This source is a focused `codegen-llvm` test for Option niche and slice representation lowering. The leading/source comments frame the expected behavior as: ! Test that the derived implementation of `PartialEq` for `Option` is not fully ! optimized by LLVM. If this starts passing, the test and manual impl should ! be removed. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `Option`, `non_zero_eq`.
- Data/type definitions: `Option`.
- Codegen-relevant item attributes observed:
- `#[no_mangle]`
- Behavioral features exercised:
- exports stable symbol names for FileCheck matching.
- uses non-zero/niche-carrying types.
- uses `Option` representations and niche encodings.
- Export surface: 2 `pub` occurrence(s) and 1 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 1 function(s): `non_zero_eq`.
- Control flow includes Rust branch or pattern constructs that are lowered into LLVM blocks and are checked through the surrounding IR expectations.

## Dependencies
- Compiletest directives and target constraints:
- `//@ known-bug: #49892`
- `//@ compile-flags: -Copt-level=3 -Zmerge-functions=disabled`
- Crate attributes:
- `#![crate_type = "lib"]`
- Imports and external crates:
- `use std::num::NonZero;`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 4 check/comment assertion line(s), covering: `symbol labels`, `return instruction shape`.

## Risks
- The main maintenance risk is that FileCheck patterns may be either too strict for harmless LLVM formatting changes or too loose to catch a real regression.

## Test/Build Signals
- Source size: 23 line(s).
- Test directives: 2 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: -Copt-level=3 -Zmerge-functions=disabled`
- FileCheck/assertion comments: 4 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
