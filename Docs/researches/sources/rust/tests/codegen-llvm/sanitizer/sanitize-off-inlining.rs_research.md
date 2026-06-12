# Research: sources/rust/tests/codegen-llvm/sanitizer/sanitize-off-inlining.rs

## Purpose
This source is a focused `codegen-llvm` test for sanitizer-specific LLVM attributes or instrumentation. The leading/source comments frame the expected behavior as: Verifies that sanitize(xyz = "off") attribute prevents inlining when given sanitizer is enabled, but has no effect on inlining otherwise. . Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `test`, `random_inline`.
- Codegen-relevant item attributes observed:
- `#[no_mangle]`
- `#[inline]`
- `#[no_mangle]`
- Behavioral features exercised:
- uses `unsafe` blocks or unsafe attributes, so it exercises codegen paths where LLVM attributes must remain sound despite operations Rust cannot fully check.
- exports stable symbol names for FileCheck matching.
- Export surface: 2 `pub` occurrence(s) and 2 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 2 function(s): `test`, `random_inline`.
- Unsafe blocks/attributes create the exact operations under test, such as raw pointer access, ABI-sensitive calls, sanitizer suppression, or naked assembly.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ needs-sanitizer-address`
- `//@ needs-sanitizer-leak`
- `//@ revisions: ASAN LSAN`
- `//@       compile-flags: -C unsafe-allow-abi-mismatch=sanitizer`
- `//@       compile-flags: -Copt-level=3 -Zmir-opt-level=4 -Ctarget-feature=-crt-static`
- `//@[ASAN] compile-flags: -Zsanitizer=address`
- `//@[LSAN] compile-flags: -Zsanitizer=leak`
- Crate attributes:
- `#![crate_type = "lib"]`
- `#![feature(sanitize)]`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 6 check/comment assertion line(s), covering: `call instruction shape`.

## Risks
- Target-specific expectations can fail when LLVM changes ABI spelling, object format directives, or default target features.
- Sanitizer tests depend on optional toolchain support and may be sensitive to LLVM sanitizer pass naming or metadata changes.

## Test/Build Signals
- Source size: 31 line(s).
- Test directives: 7 `//@` directive line(s).
- Compile flags observed:
- `//@       compile-flags: -C unsafe-allow-abi-mismatch=sanitizer`
- `//@       compile-flags: -Copt-level=3 -Zmir-opt-level=4 -Ctarget-feature=-crt-static`
- `//@[ASAN] compile-flags: -Zsanitizer=address`
- `//@[LSAN] compile-flags: -Zsanitizer=leak`
- Revision/target gating observed:
- `//@ revisions: ASAN LSAN`
- `//@[ASAN] compile-flags: -Zsanitizer=address`
- `//@[LSAN] compile-flags: -Zsanitizer=leak`
- Availability gates observed:
- `//@ needs-sanitizer-address`
- `//@ needs-sanitizer-leak`
- FileCheck/assertion comments: 6 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
