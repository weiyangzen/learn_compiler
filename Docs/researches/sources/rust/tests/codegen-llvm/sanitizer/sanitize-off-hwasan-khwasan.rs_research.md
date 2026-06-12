# Research: sources/rust/tests/codegen-llvm/sanitizer/sanitize-off-hwasan-khwasan.rs

## Purpose
This source is a focused `codegen-llvm` test for sanitizer-specific LLVM attributes or instrumentation. The leading/source comments frame the expected behavior as: Verifies that the `#[sanitize(hwaddress = "off")]` attribute also turns off the kernel hardware-assisted address sanitizer. . Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `unsanitized`, `sanitized`.
- Codegen-relevant item attributes observed:
- `#[no_mangle]`
- `#[no_mangle]`
- Behavioral features exercised:
- exports stable symbol names for FileCheck matching.
- Export surface: 2 `pub` occurrence(s) and 2 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 2 function(s): `unsanitized`, `sanitized`.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ add-minicore`
- `//@ compile-flags: -Zsanitizer=kernel-hwaddress --target aarch64-unknown-none`
- `//@ compile-flags: -Ctarget-feature=-crt-static -Copt-level=0`
- `//@ needs-llvm-components: aarch64`
- Crate attributes:
- `#![crate_type = "rlib"]`
- `#![feature(no_core, sanitize, lang_items)]`
- `#![no_core]`
- Imports and external crates:
- `extern crate minicore;`
- `use minicore::*;`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 10 check/comment assertion line(s), covering: `negative assertions`, `symbol labels`, `sanitizer attributes`, `call instruction shape`.

## Risks
- Target-specific expectations can fail when LLVM changes ABI spelling, object format directives, or default target features.
- Negative FileCheck assertions are brittle around optimizer scheduling and incidental IR emitted between neighboring positive checks.
- Sanitizer tests depend on optional toolchain support and may be sensitive to LLVM sanitizer pass naming or metadata changes.

## Test/Build Signals
- Source size: 35 line(s).
- Test directives: 4 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: -Zsanitizer=kernel-hwaddress --target aarch64-unknown-none`
- `//@ compile-flags: -Ctarget-feature=-crt-static -Copt-level=0`
- Availability gates observed:
- `//@ needs-llvm-components: aarch64`
- FileCheck/assertion comments: 10 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
