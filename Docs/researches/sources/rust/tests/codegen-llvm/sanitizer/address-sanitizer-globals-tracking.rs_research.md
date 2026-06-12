# Research: sources/rust/tests/codegen-llvm/sanitizer/address-sanitizer-globals-tracking.rs

## Purpose
This source is a focused `codegen-llvm` test for sanitizer-specific LLVM attributes or instrumentation. The leading/source comments frame the expected behavior as: Verifies that AddressSanitizer symbols show up as expected in LLVM IR with `-Zsanitizer`. This is a regression test for https://github.com/rust-lang/rust/issues/113404 . Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: None declared in this file beyond compiler-generated test entry points.
- Codegen-relevant item attributes observed:
- `#[no_mangle]`
- Behavioral features exercised:
- uses `unsafe` blocks or unsafe attributes, so it exercises codegen paths where LLVM attributes must remain sound despite operations Rust cannot fully check.
- exports stable symbol names for FileCheck matching.
- Export surface: 1 `pub` occurrence(s) and 1 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- Control flow includes Rust branch or pattern constructs that are lowered into LLVM blocks and are checked through the surrounding IR expectations.
- Unsafe blocks/attributes create the exact operations under test, such as raw pointer access, ABI-sensitive calls, sanitizer suppression, or naked assembly.

## Dependencies
- Compiletest directives and target constraints:
- `//@ needs-sanitizer-address`
- `//@ only-linux`
- `//@ revisions:ASAN ASAN-FAT-LTO`
- `//@ compile-flags: -Zsanitizer=address -Ctarget-feature=-crt-static -C unsafe-allow-abi-mismatch=sanitizer`
- `//@[ASAN-FAT-LTO] compile-flags: -Cprefer-dynamic=false -Clto=fat`
- Crate attributes:
- `#![crate_type = "staticlib"]`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface is minimal or inherited; the file still contributes compile/build coverage through its directives and definitions.

## Risks
- Target-specific expectations can fail when LLVM changes ABI spelling, object format directives, or default target features.
- Sanitizer tests depend on optional toolchain support and may be sensitive to LLVM sanitizer pass naming or metadata changes.

## Test/Build Signals
- Source size: 44 line(s).
- Test directives: 5 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: -Zsanitizer=address -Ctarget-feature=-crt-static -C unsafe-allow-abi-mismatch=sanitizer`
- `//@[ASAN-FAT-LTO] compile-flags: -Cprefer-dynamic=false -Clto=fat`
- Revision/target gating observed:
- `//@ revisions:ASAN ASAN-FAT-LTO`
- `//@[ASAN-FAT-LTO] compile-flags: -Cprefer-dynamic=false -Clto=fat`
- Availability gates observed:
- `//@ needs-sanitizer-address`
- `//@ only-linux`
- FileCheck/assertion comments: 3 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
