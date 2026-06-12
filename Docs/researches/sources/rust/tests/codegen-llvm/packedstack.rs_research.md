# Research: sources/rust/tests/codegen-llvm/packedstack.rs

## Purpose
This source is a focused `codegen-llvm` test for Rust LLVM codegen behavior for `packedstack`. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `test_packedstack`.
- Codegen-relevant item attributes observed:
- `#[no_mangle]`
- Behavioral features exercised:
- exports stable symbol names for FileCheck matching.
- Export surface: 1 `pub` occurrence(s) and 1 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 1 function(s): `test_packedstack`.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ add-minicore`
- `//@ compile-flags: -Copt-level=3 --crate-type=lib --target=s390x-unknown-none-softfloat -Zpacked-stack`
- `//@ needs-llvm-components: systemz`
- Crate attributes:
- `#![feature(s390x_target_feature)]`
- `#![crate_type = "lib"]`
- `#![feature(no_core, lang_items)]`
- `#![no_core]`
- Imports and external crates:
- `extern crate minicore;`
- `use minicore::*;`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface is minimal or inherited; the file still contributes compile/build coverage through its directives and definitions.

## Risks
- Target-specific expectations can fail when LLVM changes ABI spelling, object format directives, or default target features.

## Test/Build Signals
- Source size: 18 line(s).
- Test directives: 3 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: -Copt-level=3 --crate-type=lib --target=s390x-unknown-none-softfloat -Zpacked-stack`
- Availability gates observed:
- `//@ needs-llvm-components: systemz`
- FileCheck/assertion comments: 2 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
