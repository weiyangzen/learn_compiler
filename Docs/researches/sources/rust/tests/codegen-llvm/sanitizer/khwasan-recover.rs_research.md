# Research: sources/rust/tests/codegen-llvm/sanitizer/khwasan-recover.rs

## Purpose
This source is a focused `codegen-llvm` test for sanitizer-specific LLVM attributes or instrumentation. The leading/source comments frame the expected behavior as: Verifies that KernelHWAddressSanitizer recovery mode can be enabled with -Zsanitizer-recover=kernel-hwaddress. . Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `penguin`.
- Codegen-relevant item attributes observed:
- `#[no_mangle]`
- Behavioral features exercised:
- uses `unsafe` blocks or unsafe attributes, so it exercises codegen paths where LLVM attributes must remain sound despite operations Rust cannot fully check.
- exports stable symbol names for FileCheck matching.
- Export surface: 1 `pub` occurrence(s) and 1 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 1 function(s): `penguin`.
- Unsafe blocks/attributes create the exact operations under test, such as raw pointer access, ABI-sensitive calls, sanitizer suppression, or naked assembly.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ add-minicore`
- `//@ needs-llvm-components: aarch64`
- `//@ revisions: KHWASAN KHWASAN-RECOVER`
- `//@ no-prefer-dynamic`
- `//@ compile-flags: -Copt-level=0`
- `//@ compile-flags: -Zsanitizer=kernel-hwaddress --target aarch64-unknown-none`
- `//@[KHWASAN-RECOVER] compile-flags: -Zsanitizer-recover=kernel-hwaddress`
- Crate attributes:
- `#![feature(no_core, sanitize, lang_items)]`
- `#![no_core]`
- `#![crate_type = "lib"]`
- Imports and external crates:
- `extern crate minicore;`
- `use minicore::*;`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 10 check/comment assertion line(s), covering: `call instruction shape`, `return instruction shape`, `load lowering`.

## Risks
- Target-specific expectations can fail when LLVM changes ABI spelling, object format directives, or default target features.
- Sanitizer tests depend on optional toolchain support and may be sensitive to LLVM sanitizer pass naming or metadata changes.

## Test/Build Signals
- Source size: 34 line(s).
- Test directives: 7 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: -Copt-level=0`
- `//@ compile-flags: -Zsanitizer=kernel-hwaddress --target aarch64-unknown-none`
- `//@[KHWASAN-RECOVER] compile-flags: -Zsanitizer-recover=kernel-hwaddress`
- Revision/target gating observed:
- `//@ revisions: KHWASAN KHWASAN-RECOVER`
- `//@[KHWASAN-RECOVER] compile-flags: -Zsanitizer-recover=kernel-hwaddress`
- Availability gates observed:
- `//@ needs-llvm-components: aarch64`
- FileCheck/assertion comments: 10 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
