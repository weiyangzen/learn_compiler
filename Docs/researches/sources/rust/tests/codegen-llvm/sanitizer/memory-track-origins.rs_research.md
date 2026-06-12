# Research: sources/rust/tests/codegen-llvm/sanitizer/memory-track-origins.rs

## Purpose
This source is a focused `codegen-llvm` test for sanitizer-specific LLVM attributes or instrumentation. The leading/source comments frame the expected behavior as: Verifies that MemorySanitizer track-origins level can be controlled with -Zsanitizer-memory-track-origins option. . Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `copy`.
- Codegen-relevant item attributes observed:
- `#[no_mangle]`
- Behavioral features exercised:
- uses `unsafe` blocks or unsafe attributes, so it exercises codegen paths where LLVM attributes must remain sound despite operations Rust cannot fully check.
- exports stable symbol names for FileCheck matching.
- Export surface: 1 `pub` occurrence(s) and 1 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 1 function(s): `copy`.
- Unsafe blocks/attributes create the exact operations under test, such as raw pointer access, ABI-sensitive calls, sanitizer suppression, or naked assembly.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ needs-sanitizer-memory`
- `//@ revisions:MSAN-0 MSAN-1 MSAN-2 MSAN-1-LTO MSAN-2-LTO`
- `//@ compile-flags: -Zsanitizer=memory -Ctarget-feature=-crt-static -C unsafe-allow-abi-mismatch=sanitizer`
- `//@[MSAN-1] compile-flags: -Zsanitizer-memory-track-origins=1`
- `//@[MSAN-2] compile-flags: -Zsanitizer-memory-track-origins`
- `//@[MSAN-1-LTO] compile-flags: -Zsanitizer-memory-track-origins=1 -C lto=fat`
- `//@[MSAN-2-LTO] compile-flags: -Zsanitizer-memory-track-origins -C lto=fat`
- Crate attributes:
- `#![crate_type = "lib"]`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 11 check/comment assertion line(s), covering: `call instruction shape`.

## Risks
- Target-specific expectations can fail when LLVM changes ABI spelling, object format directives, or default target features.
- Sanitizer tests depend on optional toolchain support and may be sensitive to LLVM sanitizer pass naming or metadata changes.

## Test/Build Signals
- Source size: 31 line(s).
- Test directives: 7 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: -Zsanitizer=memory -Ctarget-feature=-crt-static -C unsafe-allow-abi-mismatch=sanitizer`
- `//@[MSAN-1] compile-flags: -Zsanitizer-memory-track-origins=1`
- `//@[MSAN-2] compile-flags: -Zsanitizer-memory-track-origins`
- `//@[MSAN-1-LTO] compile-flags: -Zsanitizer-memory-track-origins=1 -C lto=fat`
- `//@[MSAN-2-LTO] compile-flags: -Zsanitizer-memory-track-origins -C lto=fat`
- Revision/target gating observed:
- `//@ revisions:MSAN-0 MSAN-1 MSAN-2 MSAN-1-LTO MSAN-2-LTO`
- `//@[MSAN-1] compile-flags: -Zsanitizer-memory-track-origins=1`
- `//@[MSAN-2] compile-flags: -Zsanitizer-memory-track-origins`
- `//@[MSAN-1-LTO] compile-flags: -Zsanitizer-memory-track-origins=1 -C lto=fat`
- `//@[MSAN-2-LTO] compile-flags: -Zsanitizer-memory-track-origins -C lto=fat`
- Availability gates observed:
- `//@ needs-sanitizer-memory`
- FileCheck/assertion comments: 11 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
