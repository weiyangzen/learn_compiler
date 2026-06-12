# Research: sources/rust/tests/codegen-llvm/move-operands.rs

## Purpose
This source is a focused `codegen-llvm` test for Rust LLVM codegen behavior for `move operands`. The leading/source comments frame the expected behavior as: Verify that optimized MIR only copies `a` once. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `f`.
- Codegen-relevant item attributes observed:
- `#[no_mangle]`
- Behavioral features exercised:
- exports stable symbol names for FileCheck matching.
- Export surface: 1 `pub` occurrence(s) and 1 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 1 function(s): `f`.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ compile-flags: -Copt-level=3 -C no-prepopulate-passes`
- Crate attributes:
- `#![crate_type = "lib"]`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 2 check/comment assertion line(s), covering: `negative assertions`, `call instruction shape`.

## Risks
- Negative FileCheck assertions are brittle around optimizer scheduling and incidental IR emitted between neighboring positive checks.

## Test/Build Signals
- Source size: 13 line(s).
- Test directives: 1 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: -Copt-level=3 -C no-prepopulate-passes`
- FileCheck/assertion comments: 2 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
