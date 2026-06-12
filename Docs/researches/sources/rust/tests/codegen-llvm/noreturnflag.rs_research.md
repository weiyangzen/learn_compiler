# Research: sources/rust/tests/codegen-llvm/noreturnflag.rs

## Purpose
This source is a focused `codegen-llvm` test for Rust LLVM codegen behavior for `noreturnflag`. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `foo`, `EmptyEnum`, `bar`.
- Data/type definitions: `EmptyEnum`.
- Codegen-relevant item attributes observed:
- `#[no_mangle]`
- `#[no_mangle]`
- Behavioral features exercised:
- contains diverging `loop {}` bodies to force signature emission without relying on normal returns.
- exports stable symbol names for FileCheck matching.
- Export surface: 3 `pub` occurrence(s) and 2 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 2 function(s): `foo`, `bar`.
- Several bodies intentionally diverge with `loop {}` so the test can assert ABI/signature lowering independently of a concrete implementation return path.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ compile-flags: -g -C no-prepopulate-passes`
- Crate attributes:
- `#![crate_type = "lib"]`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 5 check/comment assertion line(s), covering: `noreturn attributes`, `return instruction shape`.

## Risks
- The main maintenance risk is that FileCheck patterns may be either too strict for harmless LLVM formatting changes or too loose to catch a real regression.

## Test/Build Signals
- Source size: 22 line(s).
- Test directives: 1 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: -g -C no-prepopulate-passes`
- FileCheck/assertion comments: 5 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
