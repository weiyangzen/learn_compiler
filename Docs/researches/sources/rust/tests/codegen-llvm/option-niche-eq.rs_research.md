# Research: sources/rust/tests/codegen-llvm/option-niche-eq.rs

## Purpose
This source is a focused `codegen-llvm` test for Option niche and slice representation lowering. The leading/source comments frame the expected behavior as: FIXME(#49892) This currently relies on a manual implementation of `PartialOrd`/`Ord` for `Option` Once LLVM is better able to optimize this pattern, we can return to using a derive. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `non_zero_eq`, `non_zero_signed_eq`, `non_zero_ord`, `non_null_eq`, `ordering_eq`, `EnumWithNiche`, `niche_eq`, `bool_eq`, `bool_ref_eq`.
- Data/type definitions: `EnumWithNiche`.
- Codegen-relevant item attributes observed:
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- Behavioral features exercised:
- exports stable symbol names for FileCheck matching.
- uses non-zero/niche-carrying types.
- uses `Option` representations and niche encodings.
- Export surface: 9 `pub` occurrence(s) and 8 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 8 function(s): `non_zero_eq`, `non_zero_signed_eq`, `non_zero_ord`, `non_null_eq`, `ordering_eq`, `niche_eq`, `bool_eq`, `bool_ref_eq`.
- Control flow includes Rust branch or pattern constructs that are lowered into LLVM blocks and are checked through the surrounding IR expectations.

## Dependencies
- Compiletest directives and target constraints:
- `//@ compile-flags: -Copt-level=3 -Zmerge-functions=disabled`
- Crate attributes:
- `#![crate_type = "lib"]`
- Imports and external crates:
- `extern crate core;`
- `use core::cmp::Ordering;`
- `use core::num::NonZero;`
- `use core::ptr::NonNull;`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 34 check/comment assertion line(s), covering: `symbol labels`, `return instruction shape`, `load lowering`.

## Risks
- The main maintenance risk is that FileCheck patterns may be either too strict for harmless LLVM formatting changes or too loose to catch a real regression.

## Test/Build Signals
- Source size: 95 line(s).
- Test directives: 1 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: -Copt-level=3 -Zmerge-functions=disabled`
- FileCheck/assertion comments: 34 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
