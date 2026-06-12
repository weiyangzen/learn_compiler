# Research: sources/rust/tests/codegen-llvm/patchable-function-entry/patchable-function-entry-both-flags.rs

## Purpose
This source is a focused `codegen-llvm` test for patchable function entry flag plumbing. The leading/source comments frame the expected behavior as: This should have the default, as set by the compile flags The attribute should override the compile flags If we override an attribute to 0 or unset, the attribute should go away. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `fun0`, `fun1`, `fun2`, `fun3`, `fun4`, `fun5`, `fun6`.
- Codegen-relevant item attributes observed:
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- Behavioral features exercised:
- exports stable symbol names for FileCheck matching.
- Export surface: 7 `pub` occurrence(s) and 7 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 7 function(s): `fun0`, `fun1`, `fun2`, `fun3`, `fun4`, `fun5`, `fun6`.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ compile-flags: -Z patchable-function-entry=15,10`
- Crate attributes:
- `#![feature(patchable_function_entry)]`
- `#![crate_type = "lib"]`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 18 check/comment assertion line(s), covering: `negative assertions`.

## Risks
- Negative FileCheck assertions are brittle around optimizer scheduling and incidental IR emitted between neighboring positive checks.

## Test/Build Signals
- Source size: 64 line(s).
- Test directives: 1 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: -Z patchable-function-entry=15,10`
- FileCheck/assertion comments: 18 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
