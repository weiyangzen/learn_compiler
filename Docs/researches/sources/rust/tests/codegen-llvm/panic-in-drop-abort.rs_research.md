# Research: sources/rust/tests/codegen-llvm/panic-in-drop-abort.rs

## Purpose
This source is a focused `codegen-llvm` test for panic strategy and unwinding metadata. The leading/source comments frame the expected behavior as: Ensure that unwinding code paths are eliminated from the output after optimization. This test uses ignore-msvc, because the expected optimization does not happen on targets using. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `ExternDrop`, `drop`, `extern_drop`, `AssertNeverDrop`, `should_not_appear_in_output`, `normal_drop`, `indirect_drop`.
- Data/type definitions: `ExternDrop`, `AssertNeverDrop`.
- Codegen-relevant item attributes observed:
- `#[inline(always)]`
- `#[inline(always)]`
- `#[no_mangle]`
- `#[no_mangle]`
- Behavioral features exercised:
- uses `unsafe` blocks or unsafe attributes, so it exercises codegen paths where LLVM attributes must remain sound despite operations Rust cannot fully check.
- uses C ABI functions, binding the expected IR to target ABI classification rules.
- exports stable symbol names for FileCheck matching.
- uses `Box` ownership or pointer lowering.
- Export surface: 3 `pub` occurrence(s) and 2 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 6 function(s): `drop`, `extern_drop`, `should_not_appear_in_output`, `normal_drop`, `indirect_drop`.
- Control flow includes Rust branch or pattern constructs that are lowered into LLVM blocks and are checked through the surrounding IR expectations.
- Unsafe blocks/attributes create the exact operations under test, such as raw pointer access, ABI-sensitive calls, sanitizer suppression, or naked assembly.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ compile-flags: -Z panic-in-drop=abort -Copt-level=3`
- `//@ ignore-msvc`
- Crate attributes:
- `#![crate_type = "lib"]`
- Imports and external crates:
- `use std::any::Any;`
- `use std::mem::forget;`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 2 check/comment assertion line(s), covering: `negative assertions`, `call instruction shape`.

## Risks
- Target-specific expectations can fail when LLVM changes ABI spelling, object format directives, or default target features.
- Negative FileCheck assertions are brittle around optimizer scheduling and incidental IR emitted between neighboring positive checks.

## Test/Build Signals
- Source size: 57 line(s).
- Test directives: 2 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: -Z panic-in-drop=abort -Copt-level=3`
- Availability gates observed:
- `//@ ignore-msvc`
- FileCheck/assertion comments: 2 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
