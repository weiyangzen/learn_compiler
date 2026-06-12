# Research: sources/rust/tests/codegen-llvm/no-assumes-on-casts.rs

## Purpose
This source is a focused `codegen-llvm` test for Rust LLVM codegen behavior for `no assumes on casts`. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `fna`, `fnb`.
- Codegen-relevant item attributes observed:
- `#[no_mangle]`
- `#[no_mangle]`
- Behavioral features exercised:
- exports stable symbol names for FileCheck matching.
- Export surface: 2 `pub` occurrence(s) and 2 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 2 function(s): `fna`, `fnb`.

## Dependencies
- Compiletest directives and target constraints:
- `//@ compile-flags: -Cno-prepopulate-passes`
- Crate attributes:
- `#![crate_type = "lib"]`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 6 check/comment assertion line(s), covering: `negative assertions`, `symbol labels`.

## Risks
- Negative FileCheck assertions are brittle around optimizer scheduling and incidental IR emitted between neighboring positive checks.

## Test/Build Signals
- Source size: 19 line(s).
- Test directives: 1 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: -Cno-prepopulate-passes`
- FileCheck/assertion comments: 6 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
