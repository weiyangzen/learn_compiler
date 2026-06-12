# Research: sources/rust/tests/codegen-llvm/precondition-checks.rs

## Purpose
This source is a focused `codegen-llvm` test for Rust LLVM codegen behavior for `precondition checks`. The leading/source comments frame the expected behavior as: This test ensures that in a debug build which turns off debug assertions, we do not monomorphize any of the standard library's unsafe precondition checks. The naive codegen of those checks contains the actual check underneath an `if false`, which. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `nonnull_new`.
- Codegen-relevant item attributes observed:
- `#[no_mangle]`
- Behavioral features exercised:
- uses `unsafe` blocks or unsafe attributes, so it exercises codegen paths where LLVM attributes must remain sound despite operations Rust cannot fully check.
- exports stable symbol names for FileCheck matching.
- Export surface: 1 `pub` occurrence(s) and 1 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 1 function(s): `nonnull_new`.
- Control flow includes Rust branch or pattern constructs that are lowered into LLVM blocks and are checked through the surrounding IR expectations.
- Unsafe blocks/attributes create the exact operations under test, such as raw pointer access, ABI-sensitive calls, sanitizer suppression, or naked assembly.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ compile-flags: -Cno-prepopulate-passes -Copt-level=0 -Cdebug-assertions=no`
- Crate attributes:
- `#![crate_type = "lib"]`
- Imports and external crates:
- `use std::ptr::NonNull;`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 5 check/comment assertion line(s), covering: `negative assertions`, `symbol labels`, `call instruction shape`.

## Risks
- Negative FileCheck assertions are brittle around optimizer scheduling and incidental IR emitted between neighboring positive checks.
- Attribute checks encode subtle validity constraints; over-emitting an attribute can become unsound even if the IR still compiles.

## Test/Build Signals
- Source size: 25 line(s).
- Test directives: 1 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: -Cno-prepopulate-passes -Copt-level=0 -Cdebug-assertions=no`
- FileCheck/assertion comments: 5 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
