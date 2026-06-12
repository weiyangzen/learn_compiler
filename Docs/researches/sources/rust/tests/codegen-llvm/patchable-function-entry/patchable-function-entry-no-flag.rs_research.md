# Research: sources/rust/tests/codegen-llvm/patchable-function-entry/patchable-function-entry-no-flag.rs

## Purpose
This source is a focused `codegen-llvm` test for patchable function entry flag plumbing. The leading/source comments frame the expected behavior as: No patchable function entry should be set The attribute should work even without compiler flags The attribute should work even without compiler flags.

## Important APIs/Data Structures
- Rust items under test: `fun0`, `fun1`, `fun2`, `fun3`.
- Codegen-relevant item attributes observed:
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- Behavioral features exercised:
- exports stable symbol names for FileCheck matching.
- Export surface: 4 `pub` occurrence(s) and 4 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 4 function(s): `fun0`, `fun1`, `fun2`, `fun3`.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- No explicit compiletest directives are present in this source; it relies on the surrounding `codegen-llvm` test harness defaults.
- Crate attributes:
- `#![feature(patchable_function_entry)]`
- `#![crate_type = "lib"]`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 11 check/comment assertion line(s), covering: `negative assertions`.

## Risks
- Negative FileCheck assertions are brittle around optimizer scheduling and incidental IR emitted between neighboring positive checks.

## Test/Build Signals
- Source size: 39 line(s).
- Test directives: 0 `//@` directive line(s).
- FileCheck/assertion comments: 11 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
