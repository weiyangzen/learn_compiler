# Research: sources/rust/tests/codegen-llvm/mir-aggregate-no-alloca.rs

## Purpose
This source is a focused `codegen-llvm` test for Rust LLVM codegen behavior for `mir aggregate no alloca`. The leading/source comments frame the expected behavior as: 32-bit systems will return 128bit values using a return area pointer. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `Transparent32`, `make_transparent`, `make_closure`, `TransparentPair`, `make_transparent_pair`, `make_2_tuple`, `make_cell_of_bool`, `make_cell_of_bool_and_short`, `make_tuple_of_bools`, `Struct0`, `make_struct_0`, `Struct1`, `make_struct_1`, `Struct2Asc`, `make_struct_2_asc`, `Struct2Desc`, `make_struct_2_desc`.
- Data/type definitions: `Transparent32`, `TransparentPair`, `Struct0`, `Struct1`, `Struct2Asc`, `Struct2Desc`.
- Codegen-relevant item attributes observed:
- `#[repr(transparent)]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[repr(transparent)]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- Behavioral features exercised:
- uses transparent wrappers whose ABI should match their single non-ZST field.
- exports stable symbol names for FileCheck matching.
- Export surface: 17 `pub` occurrence(s) and 11 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 11 function(s): `make_transparent`, `make_closure`, `make_transparent_pair`, `make_2_tuple`, `make_cell_of_bool`, `make_cell_of_bool_and_short`, `make_tuple_of_bools`, `make_struct_0`, `make_struct_1`, `make_struct_2_asc`, `make_struct_2_desc`.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ revisions: bit32 bit64`
- `//@[bit32] only-32bit`
- `//@[bit64] only-64bit`
- `//@ compile-flags: -Copt-level=3 -C no-prepopulate-passes -Z randomize-layout=no`
- Crate attributes:
- `#![crate_type = "lib"]`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 54 check/comment assertion line(s), covering: `negative assertions`, `symbol labels`, `signature continuations`, `stack allocation absence/presence`, `defined-value attributes`, `return instruction shape`, `store lowering`, `pointer arithmetic`.

## Risks
- Target-specific expectations can fail when LLVM changes ABI spelling, object format directives, or default target features.
- Negative FileCheck assertions are brittle around optimizer scheduling and incidental IR emitted between neighboring positive checks.
- Attribute checks encode subtle validity constraints; over-emitting an attribute can become unsound even if the IR still compiles.
- Transparent representation checks are ABI-sensitive and can differ for aggregates, ZST fields, vector types, and platform calling conventions.

## Test/Build Signals
- Source size: 137 line(s).
- Test directives: 4 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: -Copt-level=3 -C no-prepopulate-passes -Z randomize-layout=no`
- Revision/target gating observed:
- `//@ revisions: bit32 bit64`
- `//@[bit32] only-32bit`
- `//@[bit64] only-64bit`
- Availability gates observed:
- `//@[bit32] only-32bit`
- `//@[bit64] only-64bit`
- FileCheck/assertion comments: 54 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
