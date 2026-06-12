# Research: sources/rust/tests/codegen-llvm/overaligned-constant.rs

## Purpose
This source is a focused `codegen-llvm` test for Rust LLVM codegen behavior for `overaligned constant`. The leading/source comments frame the expected behavior as: GVN may create indirect constants with higher alignment than their type requires. Verify that we do not ICE during codegen, and that the LLVM constant has the higher alignment. . Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `S`, `SmallStruct`, `overaligned_constant`.
- Data/type definitions: `S`, `SmallStruct`.
- Codegen-relevant item attributes observed:
- `#[no_mangle]`
- Behavioral features exercised:
- exports stable symbol names for FileCheck matching.
- uses `Option` representations and niche encodings.
- Export surface: 1 `pub` occurrence(s) and 1 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 1 function(s): `overaligned_constant`.
- Control flow includes Rust branch or pattern constructs that are lowered into LLVM blocks and are checked through the surrounding IR expectations.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ compile-flags: -Zmir-opt-level=0 -Zmir-enable-passes=+GVN`
- `//@ compile-flags: -Cno-prepopulate-passes --crate-type=lib`
- `//@ only-64bit`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 5 check/comment assertion line(s), covering: `symbol labels`, `signature continuations`, `stack allocation absence/presence`, `call instruction shape`.

## Risks
- Target-specific expectations can fail when LLVM changes ABI spelling, object format directives, or default target features.

## Test/Build Signals
- Source size: 35 line(s).
- Test directives: 3 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: -Zmir-opt-level=0 -Zmir-enable-passes=+GVN`
- `//@ compile-flags: -Cno-prepopulate-passes --crate-type=lib`
- Availability gates observed:
- `//@ only-64bit`
- FileCheck/assertion comments: 5 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
