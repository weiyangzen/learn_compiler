# Research: sources/rust/tests/codegen-llvm/noalias-freeze.rs

## Purpose
This source is a focused `codegen-llvm` test for LLVM `noalias` and alias-analysis attributes. The leading/source comments frame the expected behavior as: References returned by a Frozen pointer type could be marked as "noalias", which caused miscompilation errors. This test runs the most minimal possible code that can reproduce this bug,. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `project`, `dummy`, `foo`.
- Codegen-relevant item attributes observed:
- `#[no_mangle]`
- Behavioral features exercised:
- exports stable symbol names for FileCheck matching.
- Export surface: 1 `pub` occurrence(s) and 1 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 3 function(s): `project`, `dummy`, `foo`.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ compile-flags: -Copt-level=1`
- Crate attributes:
- `#![crate_type = "lib"]`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 2 check/comment assertion line(s), covering: `negative assertions`, `symbol labels`, `aliasing attributes`.

## Risks
- Negative FileCheck assertions are brittle around optimizer scheduling and incidental IR emitted between neighboring positive checks.
- Attribute checks encode subtle validity constraints; over-emitting an attribute can become unsound even if the IR still compiles.

## Test/Build Signals
- Source size: 23 line(s).
- Test directives: 1 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: -Copt-level=1`
- FileCheck/assertion comments: 2 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
