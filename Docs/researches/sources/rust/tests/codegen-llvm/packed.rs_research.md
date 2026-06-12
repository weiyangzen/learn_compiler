# Research: sources/rust/tests/codegen-llvm/packed.rs

## Purpose
This source is a focused `codegen-llvm` test for Rust LLVM codegen behavior for `packed`. The leading/source comments frame the expected behavior as:  check that calls whose destination is a field of a packed struct go through an alloca rather than calling the function with an. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `Packed1`, `Packed2`, `write_pkd1`, `write_pkd2`, `Array`, `BigPacked1`, `BigPacked2`, `call_pkd1`, `call_pkd2`, `write_packed_array1`, `write_packed_array2`, `repeat_packed_array1`, `repeat_packed_array2`, `Packed1Pair`, `Packed2Pair`, `pkd1_pair`, `pkd2_pair`, `Packed1NestedPair`, `Packed2NestedPair`, `pkd1_nested_pair`, `pkd2_nested_pair`.
- Data/type definitions: `Packed1`, `Packed2`, `Array`, `BigPacked1`, `BigPacked2`, `Packed1Pair`, `Packed2Pair`, `Packed1NestedPair`, `Packed2NestedPair`.
- Codegen-relevant item attributes observed:
- `#[repr(packed)]`
- `#[repr(packed(2))]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[repr(packed)]`
- `#[repr(packed(2))]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- Behavioral features exercised:
- uses packed layout, making alignment-sensitive loads/stores part of the test contract.
- exports stable symbol names for FileCheck matching.
- Export surface: 21 `pub` occurrence(s) and 12 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 12 function(s): `write_pkd1`, `write_pkd2`, `call_pkd1`, `call_pkd2`, `write_packed_array1`, `write_packed_array2`, `repeat_packed_array1`, `repeat_packed_array2`, `pkd1_pair`, `pkd2_pair`, `pkd1_nested_pair`, `pkd2_nested_pair`.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ compile-flags: -Copt-level=3 -C no-prepopulate-passes`
- Crate attributes:
- `#![crate_type = "lib"]`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 34 check/comment assertion line(s), covering: `symbol labels`, `stack allocation absence/presence`, `aliasing attributes`, `defined-value attributes`, `call instruction shape`, `return instruction shape`, `store lowering`, `load lowering`.

## Risks
- Attribute checks encode subtle validity constraints; over-emitting an attribute can become unsound even if the IR still compiles.

## Test/Build Signals
- Source size: 153 line(s).
- Test directives: 1 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: -Copt-level=3 -C no-prepopulate-passes`
- FileCheck/assertion comments: 34 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
