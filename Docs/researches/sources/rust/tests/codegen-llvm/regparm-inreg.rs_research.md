# Research: sources/rust/tests/codegen-llvm/regparm-inreg.rs

## Purpose
This source is a focused `codegen-llvm` test for Rust LLVM codegen behavior for `regparm inreg`. The leading/source comments frame the expected behavior as: Checks how `regparm` flag works with different calling conventions: marks function arguments as "inreg" like the C/C++ compilers for the platforms. x86 only. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `f1`, `f3`, `f4`, `f5`, `f6`, `S1`, `f7`, `S2`, `f8`, `f9`, `f10`, `__m128`, `f11`, `__m256`, `f12`.
- Data/type definitions: `S1`, `S2`, `__m128`, `__m256`.
- Codegen-relevant item attributes observed:
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[repr(C)]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[repr(simd)]`
- `#[no_mangle]`
- Behavioral features exercised:
- uses C ABI functions, binding the expected IR to target ABI classification rules.
- exports stable symbol names for FileCheck matching.
- Export surface: 14 `pub` occurrence(s) and 11 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 11 function(s): `f1`, `f3`, `f4`, `f5`, `f6`, `f7`, `f8`, `f9`, `f10`, `f11`, `f12`.
- Control flow includes Rust branch or pattern constructs that are lowered into LLVM blocks and are checked through the surrounding IR expectations.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ add-minicore`
- `//@ compile-flags: --target i686-unknown-linux-gnu -Cno-prepopulate-passes -Copt-level=3 -Ctarget-feature=+avx`
- `//@ needs-llvm-components: x86`
- `//@ revisions:regparm0 regparm1 regparm2 regparm3`
- `//@[regparm0] compile-flags: -Zregparm=0`
- `//@[regparm1] compile-flags: -Zregparm=1`
- `//@[regparm2] compile-flags: -Zregparm=2`
- `//@[regparm3] compile-flags: -Zregparm=3`
- Crate attributes:
- `#![crate_type = "lib"]`
- `#![no_core]`
- `#![feature(no_core, lang_items, repr_simd)]`
- Imports and external crates:
- `extern crate minicore;`
- `use minicore::*;`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 52 check/comment assertion line(s), covering: `defined-value attributes`.

## Risks
- Target-specific expectations can fail when LLVM changes ABI spelling, object format directives, or default target features.
- Attribute checks encode subtle validity constraints; over-emitting an attribute can become unsound even if the IR still compiles.

## Test/Build Signals
- Source size: 125 line(s).
- Test directives: 8 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: --target i686-unknown-linux-gnu -Cno-prepopulate-passes -Copt-level=3 -Ctarget-feature=+avx`
- `//@[regparm0] compile-flags: -Zregparm=0`
- `//@[regparm1] compile-flags: -Zregparm=1`
- `//@[regparm2] compile-flags: -Zregparm=2`
- `//@[regparm3] compile-flags: -Zregparm=3`
- Revision/target gating observed:
- `//@ revisions:regparm0 regparm1 regparm2 regparm3`
- `//@[regparm0] compile-flags: -Zregparm=0`
- `//@[regparm1] compile-flags: -Zregparm=1`
- `//@[regparm2] compile-flags: -Zregparm=2`
- `//@[regparm3] compile-flags: -Zregparm=3`
- Availability gates observed:
- `//@ needs-llvm-components: x86`
- FileCheck/assertion comments: 52 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
