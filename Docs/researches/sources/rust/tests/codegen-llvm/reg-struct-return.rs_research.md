# Research: sources/rust/tests/codegen-llvm/reg-struct-return.rs

## Purpose
This source is a focused `codegen-llvm` test for Rust LLVM codegen behavior for `reg struct return`. The leading/source comments frame the expected behavior as: Checks how `reg-struct-return` flag works with different calling conventions: Return struct with 8/16/32/64 bit size will be converted into i8/i16/i32/i64 (like abi_return_struct_as_int target spec). Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `Foo`, `Foo1`, `Foo2`, `Foo3`, `Foo4`, `Foo5`, `FooOversize1`, `FooOversize2`, `FooFloat1`, `FooFloat2`, `FooFloat3`, `f1`, `f2`, `f3`, `f4`, `f5`, `f6`, `f7`, `f8`, `f9`, `f10`, `f11`; plus 5 more.
- Data/type definitions: `Foo`, `Foo1`, `Foo2`, `Foo3`, `Foo4`, `Foo5`, `FooOversize1`, `FooOversize2`, `FooFloat1`, `FooFloat2`, `FooFloat3`.
- Codegen-relevant item attributes observed:
- `#[repr(C)]`
- `#[repr(C)]`
- `#[repr(C)]`
- `#[repr(C)]`
- `#[repr(C)]`
- `#[repr(C)]`
- `#[repr(C)]`
- `#[repr(C)]`
- `#[repr(C)]`
- `#[repr(C)]`
- `#[repr(C)]`
- `#[no_mangle]`
- Behavioral features exercised:
- uses C ABI functions, binding the expected IR to target ABI classification rules.
- exports stable symbol names for FileCheck matching.
- Export surface: 28 `pub` occurrence(s) and 16 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 16 function(s): `f1`, `f2`, `f3`, `f4`, `f5`, `f6`, `f7`, `f8`, `f9`, `f10`, `f11`, `f12`, `f13`, `f14`; plus 2 more.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ revisions: ENABLED DISABLED`
- `//@ add-minicore`
- `//@ compile-flags: --target i686-unknown-linux-gnu -Cno-prepopulate-passes -Copt-level=3`
- `//@ [ENABLED] compile-flags: -Zreg-struct-return`
- `//@ needs-llvm-components: x86`
- Crate attributes:
- `#![crate_type = "lib"]`
- `#![no_std]`
- `#![no_core]`
- `#![feature(no_core, lang_items)]`
- Imports and external crates:
- `extern crate minicore;`
- `use minicore::*;`
- `use Foo;`
- `use Foo1;`
- `use Foo2;`
- `use Foo3;`
- `use Foo4;`
- `use Foo5;`
- `use FooFloat1;`
- `use FooFloat2;`
- `use FooFloat3;`
- `use FooOversize1;`
- ... 1 more in the source file.

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 29 check/comment assertion line(s), covering: `return instruction shape`.

## Risks
- Target-specific expectations can fail when LLVM changes ABI spelling, object format directives, or default target features.

## Test/Build Signals
- Source size: 213 line(s).
- Test directives: 5 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: --target i686-unknown-linux-gnu -Cno-prepopulate-passes -Copt-level=3`
- `//@ [ENABLED] compile-flags: -Zreg-struct-return`
- Revision/target gating observed:
- `//@ revisions: ENABLED DISABLED`
- Availability gates observed:
- `//@ needs-llvm-components: x86`
- FileCheck/assertion comments: 29 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
