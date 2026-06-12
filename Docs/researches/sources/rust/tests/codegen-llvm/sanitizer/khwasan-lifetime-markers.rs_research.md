# Research: sources/rust/tests/codegen-llvm/sanitizer/khwasan-lifetime-markers.rs

## Purpose
This source is a focused `codegen-llvm` test for sanitizer-specific LLVM attributes or instrumentation. The leading/source comments frame the expected behavior as: Verifies that `-Zsanitizer=kernel-hwaddress` enables lifetime markers. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `test`.
- Export surface: 1 `pub` occurrence(s) and 0 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 1 function(s): `test`.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ add-minicore`
- `//@ compile-flags: -Zsanitizer=kernel-hwaddress -Copt-level=0`
- `//@ compile-flags: --target aarch64-unknown-none`
- `//@ needs-llvm-components: aarch64`
- Crate attributes:
- `#![crate_type = "rlib"]`
- `#![feature(no_core, lang_items)]`
- `#![no_core]`
- Imports and external crates:
- `extern crate minicore;`
- `use minicore::*;`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 3 check/comment assertion line(s), covering: `symbol labels`, `call instruction shape`.

## Risks
- Target-specific expectations can fail when LLVM changes ABI spelling, object format directives, or default target features.
- Sanitizer tests depend on optional toolchain support and may be sensitive to LLVM sanitizer pass naming or metadata changes.

## Test/Build Signals
- Source size: 20 line(s).
- Test directives: 4 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: -Zsanitizer=kernel-hwaddress -Copt-level=0`
- `//@ compile-flags: --target aarch64-unknown-none`
- Availability gates observed:
- `//@ needs-llvm-components: aarch64`
- FileCheck/assertion comments: 3 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
