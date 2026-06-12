# Research: sources/rust/tests/codegen-llvm/sanitizer/sanitizer-recover.rs

## Purpose
This source is a focused `codegen-llvm` test for sanitizer-specific LLVM attributes or instrumentation. The leading/source comments frame the expected behavior as: Verifies that AddressSanitizer and MemorySanitizer recovery mode can be enabled with -Zsanitizer-recover. . Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `penguin`, `main`.
- Codegen-relevant item attributes observed:
- `#[no_mangle]`
- Behavioral features exercised:
- uses `unsafe` blocks or unsafe attributes, so it exercises codegen paths where LLVM attributes must remain sound despite operations Rust cannot fully check.
- exports stable symbol names for FileCheck matching.
- Export surface: 1 `pub` occurrence(s) and 1 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 2 function(s): `penguin`, `main`.
- Unsafe blocks/attributes create the exact operations under test, such as raw pointer access, ABI-sensitive calls, sanitizer suppression, or naked assembly.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ needs-sanitizer-address`
- `//@ needs-sanitizer-memory`
- `//@ revisions:ASAN ASAN-RECOVER MSAN MSAN-RECOVER MSAN-RECOVER-LTO`
- `//@ no-prefer-dynamic`
- `//@                   compile-flags: -Cunsafe-allow-abi-mismatch=sanitizer`
- `//@                   compile-flags: -Ctarget-feature=-crt-static`
- `//@[ASAN]             compile-flags: -Zsanitizer=address -Copt-level=0`
- `//@[ASAN-RECOVER]     compile-flags: -Zsanitizer=address -Zsanitizer-recover=address -Copt-level=0`
- `//@[MSAN]             compile-flags: -Zsanitizer=memory`
- `//@[MSAN-RECOVER]     compile-flags: -Zsanitizer=memory  -Zsanitizer-recover=memory`
- `//@[MSAN-RECOVER-LTO] compile-flags: -Zsanitizer=memory  -Zsanitizer-recover=memory -C lto=fat`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 23 check/comment assertion line(s), covering: `defined-value attributes`, `noreturn attributes`, `call instruction shape`, `return instruction shape`, `load lowering`.

## Risks
- Target-specific expectations can fail when LLVM changes ABI spelling, object format directives, or default target features.
- Attribute checks encode subtle validity constraints; over-emitting an attribute can become unsound even if the IR still compiles.
- Sanitizer tests depend on optional toolchain support and may be sensitive to LLVM sanitizer pass naming or metadata changes.

## Test/Build Signals
- Source size: 50 line(s).
- Test directives: 11 `//@` directive line(s).
- Compile flags observed:
- `//@                   compile-flags: -Cunsafe-allow-abi-mismatch=sanitizer`
- `//@                   compile-flags: -Ctarget-feature=-crt-static`
- `//@[ASAN]             compile-flags: -Zsanitizer=address -Copt-level=0`
- `//@[ASAN-RECOVER]     compile-flags: -Zsanitizer=address -Zsanitizer-recover=address -Copt-level=0`
- `//@[MSAN]             compile-flags: -Zsanitizer=memory`
- `//@[MSAN-RECOVER]     compile-flags: -Zsanitizer=memory  -Zsanitizer-recover=memory`
- `//@[MSAN-RECOVER-LTO] compile-flags: -Zsanitizer=memory  -Zsanitizer-recover=memory -C lto=fat`
- Revision/target gating observed:
- `//@ revisions:ASAN ASAN-RECOVER MSAN MSAN-RECOVER MSAN-RECOVER-LTO`
- `//@[ASAN]             compile-flags: -Zsanitizer=address -Copt-level=0`
- `//@[ASAN-RECOVER]     compile-flags: -Zsanitizer=address -Zsanitizer-recover=address -Copt-level=0`
- `//@[MSAN]             compile-flags: -Zsanitizer=memory`
- `//@[MSAN-RECOVER]     compile-flags: -Zsanitizer=memory  -Zsanitizer-recover=memory`
- `//@[MSAN-RECOVER-LTO] compile-flags: -Zsanitizer=memory  -Zsanitizer-recover=memory -C lto=fat`
- Availability gates observed:
- `//@ needs-sanitizer-address`
- `//@ needs-sanitizer-memory`
- FileCheck/assertion comments: 23 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
