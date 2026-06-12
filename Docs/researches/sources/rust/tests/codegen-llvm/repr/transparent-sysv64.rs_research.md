# Research: sources/rust/tests/codegen-llvm/repr/transparent-sysv64.rs

## Purpose
This source is a focused `codegen-llvm` test for `repr(transparent)` ABI forwarding and aggregate classification. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `Rgb8`, `Rgb8Wrap`, `test_Rgb8Wrap`, `FloatBits`, `SmallUnion`, `test_SmallUnion`.
- Data/type definitions: `Rgb8`, `Rgb8Wrap`, `FloatBits`, `SmallUnion`.
- Codegen-relevant item attributes observed:
- `#[repr(C)]`
- `#[repr(transparent)]`
- `#[no_mangle]`
- `#[repr(C)]`
- `#[repr(transparent)]`
- `#[no_mangle]`
- Behavioral features exercised:
- contains diverging `loop {}` bodies to force signature emission without relying on normal returns.
- uses transparent wrappers whose ABI should match their single non-ZST field.
- exports stable symbol names for FileCheck matching.
- Export surface: 6 `pub` occurrence(s) and 2 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 2 function(s): `test_Rgb8Wrap`, `test_SmallUnion`.
- Several bodies intentionally diverge with `loop {}` so the test can assert ABI/signature lowering independently of a concrete implementation return path.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ add-minicore`
- `//@ revisions: linux apple win`
- `//@ compile-flags: -Copt-level=3 -C no-prepopulate-passes`
- `//@[linux] compile-flags: --target x86_64-unknown-linux-gnu`
- `//@[linux] needs-llvm-components: x86`
- `//@[apple] compile-flags: --target x86_64-apple-darwin`
- `//@[apple] needs-llvm-components: x86`
- `//@[win] compile-flags: --target x86_64-pc-windows-msvc`
- `//@[win] needs-llvm-components: x86`
- Crate attributes:
- `#![feature(no_core, lang_items)]`
- `#![crate_type = "lib"]`
- `#![no_std]`
- `#![no_core]`
- Imports and external crates:
- `extern crate minicore;`
- `use minicore::*;`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface is minimal or inherited; the file still contributes compile/build coverage through its directives and definitions.

## Risks
- Target-specific expectations can fail when LLVM changes ABI spelling, object format directives, or default target features.
- Transparent representation checks are ABI-sensitive and can differ for aggregates, ZST fields, vector types, and platform calling conventions.

## Test/Build Signals
- Source size: 49 line(s).
- Test directives: 9 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: -Copt-level=3 -C no-prepopulate-passes`
- `//@[linux] compile-flags: --target x86_64-unknown-linux-gnu`
- `//@[apple] compile-flags: --target x86_64-apple-darwin`
- `//@[win] compile-flags: --target x86_64-pc-windows-msvc`
- Revision/target gating observed:
- `//@ revisions: linux apple win`
- `//@[linux] compile-flags: --target x86_64-unknown-linux-gnu`
- `//@[linux] needs-llvm-components: x86`
- `//@[apple] compile-flags: --target x86_64-apple-darwin`
- `//@[apple] needs-llvm-components: x86`
- `//@[win] compile-flags: --target x86_64-pc-windows-msvc`
- `//@[win] needs-llvm-components: x86`
- Availability gates observed:
- `//@[linux] needs-llvm-components: x86`
- `//@[apple] needs-llvm-components: x86`
- `//@[win] needs-llvm-components: x86`
- FileCheck/assertion comments: 2 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
