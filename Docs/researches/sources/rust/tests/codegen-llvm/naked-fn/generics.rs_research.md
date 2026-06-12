# Research: sources/rust/tests/codegen-llvm/naked-fn/generics.rs

## Purpose
This source is a focused `codegen-llvm` test for `#[unsafe(naked)]` function lowering and inline assembly emission. The leading/source comments frame the expected behavior as: just making sure these symbols get used this previously ICE'd, see https://github.com/rust-lang/rust/issues/124375. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `test`, `using_const_generics`, `Invert`, `invert`, `generic_function`, `Foo`, `method`, `Bar`, `trait_method`, `naked_with_args_and_return`.
- Data/type definitions: `Invert`, `Foo`, `Bar`.
- Codegen-relevant item attributes observed:
- `#[no_mangle]`
- `#[unsafe(naked)]`
- `#[unsafe(naked)]`
- `#[no_mangle]`
- `#[repr(transparent)]`
- `#[unsafe(naked)]`
- `#[no_mangle]`
- `#[unsafe(naked)]`
- `#[no_mangle]`
- `#[unsafe(naked)]`
- `#[no_mangle]`
- Behavioral features exercised:
- uses `unsafe` blocks or unsafe attributes, so it exercises codegen paths where LLVM attributes must remain sound despite operations Rust cannot fully check.
- uses inline assembly, making the test sensitive to backend assembly syntax and target feature availability.
- uses `naked_asm!`, so prologue/epilogue suppression and section/alignment emission are central.
- uses C ABI functions, binding the expected IR to target ABI classification rules.
- uses transparent wrappers whose ABI should match their single non-ZST field.
- exports stable symbol names for FileCheck matching.
- Export surface: 3 `pub` occurrence(s) and 5 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 9 function(s): `test`, `using_const_generics`, `invert`, `generic_function`, `method`, `trait_method`, `naked_with_args_and_return`.
- Control flow includes Rust branch or pattern constructs that are lowered into LLVM blocks and are checked through the surrounding IR expectations.
- Unsafe blocks/attributes create the exact operations under test, such as raw pointer access, ABI-sensitive calls, sanitizer suppression, or naked assembly.
- For naked functions, control transfers directly through the listed assembly instructions rather than compiler-generated prologue/epilogue code.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ compile-flags: -Copt-level=3`
- `//@ only-x86_64`
- Crate attributes:
- `#![crate_type = "lib"]`
- Imports and external crates:
- `use std::arch::naked_asm;`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 19 check/comment assertion line(s), covering: `symbol labels`, `call instruction shape`, `return instruction shape`, `assembly alignment`.

## Risks
- Target-specific expectations can fail when LLVM changes ABI spelling, object format directives, or default target features.
- Naked-function tests are sensitive to assembly syntax, symbol decoration, section splitting, and exact alignment directives.
- Transparent representation checks are ABI-sensitive and can differ for aggregates, ZST fields, vector types, and platform calling conventions.

## Test/Build Signals
- Source size: 111 line(s).
- Test directives: 2 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: -Copt-level=3`
- Availability gates observed:
- `//@ only-x86_64`
- FileCheck/assertion comments: 19 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
