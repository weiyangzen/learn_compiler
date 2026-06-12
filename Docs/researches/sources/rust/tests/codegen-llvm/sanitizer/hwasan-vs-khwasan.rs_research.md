# Research: sources/rust/tests/codegen-llvm/sanitizer/hwasan-vs-khwasan.rs

## Purpose
This source is a focused `codegen-llvm` test for sanitizer-specific LLVM attributes or instrumentation. The leading/source comments frame the expected behavior as: Verifies that HWASAN and KHWASAN emit different instrumentation.  The `__hwasan_tls` symbol is unconditionally declared by LLVM's `HWAddressSanitizer` pass. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `test`.
- Codegen-relevant item attributes observed:
- `#[no_mangle]`
- Behavioral features exercised:
- exports stable symbol names for FileCheck matching.
- Export surface: 1 `pub` occurrence(s) and 1 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 1 function(s): `test`.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ add-minicore`
- `//@ revisions: hwasan khwasan`
- `//@[hwasan] compile-flags: --target aarch64-unknown-linux-gnu -Zsanitizer=hwaddress`
- `//@[hwasan] needs-llvm-components: aarch64`
- `//@[khwasan] compile-flags: --target aarch64-unknown-none -Zsanitizer=kernel-hwaddress`
- `//@[khwasan] needs-llvm-components: aarch64`
- `//@ compile-flags: -Copt-level=0`
- Crate attributes:
- `#![crate_type = "lib"]`
- `#![feature(no_core, lang_items, sanitize)]`
- `#![no_core]`
- Imports and external crates:
- `extern crate minicore;`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 11 check/comment assertion line(s), covering: `call instruction shape`.

## Risks
- Target-specific expectations can fail when LLVM changes ABI spelling, object format directives, or default target features.
- Sanitizer tests depend on optional toolchain support and may be sensitive to LLVM sanitizer pass naming or metadata changes.

## Test/Build Signals
- Source size: 41 line(s).
- Test directives: 7 `//@` directive line(s).
- Compile flags observed:
- `//@[hwasan] compile-flags: --target aarch64-unknown-linux-gnu -Zsanitizer=hwaddress`
- `//@[khwasan] compile-flags: --target aarch64-unknown-none -Zsanitizer=kernel-hwaddress`
- `//@ compile-flags: -Copt-level=0`
- Revision/target gating observed:
- `//@ revisions: hwasan khwasan`
- `//@[hwasan] compile-flags: --target aarch64-unknown-linux-gnu -Zsanitizer=hwaddress`
- `//@[hwasan] needs-llvm-components: aarch64`
- `//@[khwasan] compile-flags: --target aarch64-unknown-none -Zsanitizer=kernel-hwaddress`
- `//@[khwasan] needs-llvm-components: aarch64`
- Availability gates observed:
- `//@[hwasan] needs-llvm-components: aarch64`
- `//@[khwasan] needs-llvm-components: aarch64`
- FileCheck/assertion comments: 11 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
