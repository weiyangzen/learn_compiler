# Research: sources/rust/tests/codegen-llvm/sanitizer/cfi/emit-type-metadata-id-itanium-cxx-abi-primitive-types.rs

## Purpose
This source is a focused `codegen-llvm` test for CFI sanitizer type metadata and indirect-call checks. The leading/source comments frame the expected behavior as: Verifies that type metadata identifiers for functions are emitted correctly for primitive types. . Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `foo1`, `foo2`, `foo3`, `foo4`, `foo5`, `foo6`, `foo7`, `foo8`, `foo9`, `foo10`, `foo11`, `foo12`, `foo13`, `foo14`, `foo15`, `foo16`, `foo17`, `foo18`, `foo19`, `foo20`, `foo21`, `foo22`; plus 38 more.
- Behavioral features exercised:
- uses `unsafe` blocks or unsafe attributes, so it exercises codegen paths where LLVM attributes must remain sound despite operations Rust cannot fully check.
- Export surface: 60 `pub` occurrence(s) and 0 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 60 function(s): `foo1`, `foo2`, `foo3`, `foo4`, `foo5`, `foo6`, `foo7`, `foo8`, `foo9`, `foo10`, `foo11`, `foo12`, `foo13`, `foo14`; plus 46 more.
- Control flow includes Rust branch or pattern constructs that are lowered into LLVM blocks and are checked through the surrounding IR expectations.
- Unsafe blocks/attributes create the exact operations under test, such as raw pointer access, ABI-sensitive calls, sanitizer suppression, or naked assembly.

## Dependencies
- Compiletest directives and target constraints:
- `//@ needs-sanitizer-cfi`
- `//@ compile-flags: -Clto -Cno-prepopulate-passes -Copt-level=0 -Zsanitizer=cfi -Ctarget-feature=-crt-static -C unsafe-allow-abi-mismatch=sanitizer`
- Crate attributes:
- `#![crate_type = "lib"]`
- Imports and external crates:
- `extern crate core;`
- `use core::ffi::*;`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 118 check/comment assertion line(s), covering: `LLVM type metadata`.

## Risks
- Target-specific expectations can fail when LLVM changes ABI spelling, object format directives, or default target features.
- Sanitizer tests depend on optional toolchain support and may be sensitive to LLVM sanitizer pass naming or metadata changes.

## Test/Build Signals
- Source size: 190 line(s).
- Test directives: 2 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: -Clto -Cno-prepopulate-passes -Copt-level=0 -Zsanitizer=cfi -Ctarget-feature=-crt-static -C unsafe-allow-abi-mismatch=sanitizer`
- Availability gates observed:
- `//@ needs-sanitizer-cfi`
- FileCheck/assertion comments: 118 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
