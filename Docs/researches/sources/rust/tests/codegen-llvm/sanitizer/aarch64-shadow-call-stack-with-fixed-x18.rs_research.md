# Research: sources/rust/tests/codegen-llvm/sanitizer/aarch64-shadow-call-stack-with-fixed-x18.rs

## Purpose
This source is a focused `codegen-llvm` test for sanitizer-specific LLVM attributes or instrumentation. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `foo`.
- Codegen-relevant item attributes observed:
- `#[no_mangle]`
- Behavioral features exercised:
- exports stable symbol names for FileCheck matching.
- Export surface: 1 `pub` occurrence(s) and 1 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 1 function(s): `foo`.

## Dependencies
- Compiletest directives and target constraints:
- `//@ add-minicore`
- `//@ revisions: aarch64 android`
- `//@[aarch64] compile-flags: --target aarch64-unknown-none -Zfixed-x18 -Zsanitizer=shadow-call-stack`
- `//@[aarch64] needs-llvm-components: aarch64`
- `//@[android] compile-flags: --target aarch64-linux-android -Zsanitizer=shadow-call-stack`
- `//@[android] needs-llvm-components: aarch64`
- Crate attributes:
- `#![allow(internal_features)]`
- `#![crate_type = "rlib"]`
- `#![feature(no_core, lang_items)]`
- `#![no_core]`
- Imports and external crates:
- `extern crate minicore;`
- `use minicore::*;`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 2 check/comment assertion line(s), covering: `call instruction shape`.

## Risks
- Target-specific expectations can fail when LLVM changes ABI spelling, object format directives, or default target features.
- Sanitizer tests depend on optional toolchain support and may be sensitive to LLVM sanitizer pass naming or metadata changes.

## Test/Build Signals
- Source size: 20 line(s).
- Test directives: 6 `//@` directive line(s).
- Compile flags observed:
- `//@[aarch64] compile-flags: --target aarch64-unknown-none -Zfixed-x18 -Zsanitizer=shadow-call-stack`
- `//@[android] compile-flags: --target aarch64-linux-android -Zsanitizer=shadow-call-stack`
- Revision/target gating observed:
- `//@ revisions: aarch64 android`
- `//@[aarch64] compile-flags: --target aarch64-unknown-none -Zfixed-x18 -Zsanitizer=shadow-call-stack`
- `//@[aarch64] needs-llvm-components: aarch64`
- `//@[android] compile-flags: --target aarch64-linux-android -Zsanitizer=shadow-call-stack`
- `//@[android] needs-llvm-components: aarch64`
- Availability gates observed:
- `//@[aarch64] needs-llvm-components: aarch64`
- `//@[android] needs-llvm-components: aarch64`
- FileCheck/assertion comments: 2 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
