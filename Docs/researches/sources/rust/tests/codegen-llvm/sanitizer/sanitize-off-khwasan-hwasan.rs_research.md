# Research: sources/rust/tests/codegen-llvm/sanitizer/sanitize-off-khwasan-hwasan.rs

## Purpose
This source is a focused `codegen-llvm` test for sanitizer-specific LLVM attributes or instrumentation. The leading/source comments frame the expected behavior as: Verifies that the `#[sanitize(kernel_hwaddress = "off")]` attribute also turns off the hardware-assisted address sanitizer. . Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `unsanitized`, `sanitized`.
- Codegen-relevant item attributes observed:
- `#[no_mangle]`
- `#[no_mangle]`
- Behavioral features exercised:
- uses `unsafe` blocks or unsafe attributes, so it exercises codegen paths where LLVM attributes must remain sound despite operations Rust cannot fully check.
- exports stable symbol names for FileCheck matching.
- Export surface: 2 `pub` occurrence(s) and 2 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 2 function(s): `unsanitized`, `sanitized`.
- Unsafe blocks/attributes create the exact operations under test, such as raw pointer access, ABI-sensitive calls, sanitizer suppression, or naked assembly.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ needs-sanitizer-hwaddress`
- `//@ compile-flags: -Cunsafe-allow-abi-mismatch=sanitizer`
- `//@ compile-flags: -Ctarget-feature=-crt-static`
- `//@ compile-flags: -Zsanitizer=hwaddress -Copt-level=0`
- Crate attributes:
- `#![crate_type = "lib"]`
- `#![feature(sanitize)]`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 10 check/comment assertion line(s), covering: `negative assertions`, `symbol labels`, `sanitizer attributes`, `call instruction shape`.

## Risks
- Target-specific expectations can fail when LLVM changes ABI spelling, object format directives, or default target features.
- Negative FileCheck assertions are brittle around optimizer scheduling and incidental IR emitted between neighboring positive checks.
- Sanitizer tests depend on optional toolchain support and may be sensitive to LLVM sanitizer pass naming or metadata changes.

## Test/Build Signals
- Source size: 31 line(s).
- Test directives: 4 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: -Cunsafe-allow-abi-mismatch=sanitizer`
- `//@ compile-flags: -Ctarget-feature=-crt-static`
- `//@ compile-flags: -Zsanitizer=hwaddress -Copt-level=0`
- Availability gates observed:
- `//@ needs-sanitizer-hwaddress`
- FileCheck/assertion comments: 10 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
