# Research: sources/rust/tests/codegen-llvm/repeat-operand-zero-len.rs

## Purpose
This source is a focused `codegen-llvm` test for repeat expression operand codegen. The leading/source comments frame the expected behavior as: This test is here to hit the `Rvalue::Repeat` case in `codegen_rvalue_operand`. It only applies when the resulting array is a ZST, so the test is written in such a way as to keep MIR optimizations from seeing that fact and removing. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `Wrapper`, `do_repeat`, `trigger_repeat_zero_len`.
- Data/type definitions: `Wrapper`.
- Codegen-relevant item attributes observed:
- `#[repr(transparent)]`
- `#[inline(never)]`
- `#[no_mangle]`
- Behavioral features exercised:
- uses transparent wrappers whose ABI should match their single non-ZST field.
- exports stable symbol names for FileCheck matching.
- Export surface: 3 `pub` occurrence(s) and 1 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 2 function(s): `do_repeat`, `trigger_repeat_zero_len`.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ compile-flags: -Copt-level=1 -Cno-prepopulate-passes`
- Crate attributes:
- `#![crate_type = "lib"]`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 6 check/comment assertion line(s), covering: `negative assertions`, `symbol labels`, `stack allocation absence/presence`, `defined-value attributes`, `call instruction shape`, `return instruction shape`.

## Risks
- Negative FileCheck assertions are brittle around optimizer scheduling and incidental IR emitted between neighboring positive checks.
- Attribute checks encode subtle validity constraints; over-emitting an attribute can become unsound even if the IR still compiles.
- Transparent representation checks are ABI-sensitive and can differ for aggregates, ZST fields, vector types, and platform calling conventions.

## Test/Build Signals
- Source size: 28 line(s).
- Test directives: 1 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: -Copt-level=1 -Cno-prepopulate-passes`
- FileCheck/assertion comments: 6 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
