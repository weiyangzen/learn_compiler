# Research: sources/rust/tests/codegen-llvm/sanitizer/scs-attr-check.rs

## Purpose
This source is a focused `codegen-llvm` test for sanitizer-specific LLVM attributes or instrumentation. The leading/source comments frame the expected behavior as: This tests that the shadowcallstack attribute is applied when enabling the shadow-call-stack sanitizer. . Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `scs`, `no_scs`.
- Export surface: 2 `pub` occurrence(s) and 0 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 2 function(s): `scs`, `no_scs`.

## Dependencies
- Compiletest directives and target constraints:
- `//@ needs-sanitizer-shadow-call-stack`
- `//@ compile-flags: -Zsanitizer=shadow-call-stack`
- Crate attributes:
- `#![crate_type = "lib"]`
- `#![feature(sanitize)]`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 4 check/comment assertion line(s), covering: `negative assertions`, `sanitizer attributes`, `call instruction shape`.

## Risks
- Negative FileCheck assertions are brittle around optimizer scheduling and incidental IR emitted between neighboring positive checks.
- Sanitizer tests depend on optional toolchain support and may be sensitive to LLVM sanitizer pass naming or metadata changes.

## Test/Build Signals
- Source size: 17 line(s).
- Test directives: 2 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: -Zsanitizer=shadow-call-stack`
- Availability gates observed:
- `//@ needs-sanitizer-shadow-call-stack`
- FileCheck/assertion comments: 4 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
