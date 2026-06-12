# Research: sources/rust/tests/codegen-llvm/private-const-fn-only-used-in-const-eval.rs

## Purpose
This source is a focused `codegen-llvm` test for Rust LLVM codegen behavior for `private const fn only used in const eval`. The leading/source comments frame the expected behavior as: Check that we — where possible — don't codegen functions that are only used to evaluate static / const items, but never used in runtime code. We generally don't want to evaluate the initializer of free const items if they have. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `func0`, `func1`, `func2`, `func3`, `func4`.
- Behavioral features exercised:
- uses `Option` representations and niche encodings.
- Export surface: 5 `pub` occurrence(s) and 0 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 5 function(s): `func0`, `func1`, `func2`, `func3`, `func4`.
- Control flow includes Rust branch or pattern constructs that are lowered into LLVM blocks and are checked through the surrounding IR expectations.

## Dependencies
- Compiletest directives and target constraints:
- `//@ compile-flags: --crate-type=lib -Copt-level=0`
- Crate attributes:
- `#![feature(generic_const_items)] // only used in the last few test cases`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 5 check/comment assertion line(s), covering: `negative assertions`.

## Risks
- Negative FileCheck assertions are brittle around optimizer scheduling and incidental IR emitted between neighboring positive checks.

## Test/Build Signals
- Source size: 38 line(s).
- Test directives: 1 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: --crate-type=lib -Copt-level=0`
- FileCheck/assertion comments: 5 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
