# Research: sources/rust/tests/codegen-llvm/repr/transparent-opaque-ptr.rs

## Purpose
This source is a focused `codegen-llvm` test for `repr(transparent)` ABI forwarding and aggregate classification. The leading/source comments frame the expected behavior as: See ./transparent.rs Some platforms pass large aggregates using immediate arrays in LLVMIR Other platforms pass large aggregates using by-value struct pointer in LLVMIR. Its compile flags deliberately shape optimization, target, sanitizer, or relocation behavior before FileCheck inspects the emitted LLVM IR or assembly.

## Important APIs/Data Structures
- Rust items under test: `BigS`, `TsBigS`, `TuBigS`, `TeBigS`, `test_BigS`, `test_TsBigS`, `test_TuBigS`, `test_TeBigS`, `BigU`, `TsBigU`, `TuBigU`, `TeBigU`, `test_BigU`, `test_TsBigU`, `test_TuBigU`, `test_TeBigU`.
- Data/type definitions: `BigS`, `TsBigS`, `TuBigS`, `TeBigS`, `BigU`, `TsBigU`, `TuBigU`, `TeBigU`.
- Codegen-relevant item attributes observed:
- `#[repr(C)]`
- `#[repr(transparent)]`
- `#[repr(transparent)]`
- `#[repr(transparent)]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[no_mangle]`
- `#[repr(C)]`
- `#[repr(transparent)]`
- `#[repr(transparent)]`
- `#[repr(transparent)]`
- Behavioral features exercised:
- contains diverging `loop {}` bodies to force signature emission without relying on normal returns.
- uses C ABI functions, binding the expected IR to target ABI classification rules.
- uses transparent wrappers whose ABI should match their single non-ZST field.
- exports stable symbol names for FileCheck matching.
- Export surface: 16 `pub` occurrence(s) and 8 `#[no_mangle]` symbol anchor(s), where present, give FileCheck stable names or ABI-visible signatures.

## Control Flow
- The file defines 8 function(s): `test_BigS`, `test_TsBigS`, `test_TuBigS`, `test_TeBigS`, `test_BigU`, `test_TsBigU`, `test_TuBigU`, `test_TeBigU`.
- Several bodies intentionally diverge with `loop {}` so the test can assert ABI/signature lowering independently of a concrete implementation return path.
- Control flow includes Rust branch or pattern constructs that are lowered into LLVM blocks and are checked through the surrounding IR expectations.
- The FileCheck rules focus on the emitted calls, returns, attributes, metadata, or assembly directives rather than on runtime assertions.

## Dependencies
- Compiletest directives and target constraints:
- `//@ add-minicore`
- `//@ revisions: aarch64-linux aarch64-darwin wasm32-wasip1`
- `//@ compile-flags: -Copt-level=3 -C no-prepopulate-passes`
- `//@[aarch64-linux] compile-flags: --target aarch64-unknown-linux-gnu`
- `//@[aarch64-linux] needs-llvm-components: aarch64`
- `//@[aarch64-darwin] compile-flags: --target aarch64-apple-darwin`
- `//@[aarch64-darwin] needs-llvm-components: aarch64`
- `//@[wasm32-wasip1] compile-flags: --target wasm32-wasip1`
- `//@[wasm32-wasip1] needs-llvm-components: webassembly`
- Crate attributes:
- `#![feature(no_core, lang_items, transparent_unions)]`
- `#![crate_type = "lib"]`
- `#![no_std]`
- `#![no_core]`
- Imports and external crates:
- `extern crate minicore;`
- `use minicore::*;`

## Integration Points
- Integrated with Rust compiletest as a `tests/codegen-llvm` source; the emitted LLVM IR or assembly is matched by FileCheck-style comments in this file.
- Exercises the Rust-to-LLVM lowering boundary, especially symbol signatures, call ABI classification, attributes, metadata, target features, or sanitizer hooks implied by the file name and directives.
- FileCheck surface includes 8 check/comment assertion line(s), covering: `return instruction shape`.

## Risks
- Target-specific expectations can fail when LLVM changes ABI spelling, object format directives, or default target features.
- Transparent representation checks are ABI-sensitive and can differ for aggregates, ZST fields, vector types, and platform calling conventions.

## Test/Build Signals
- Source size: 109 line(s).
- Test directives: 9 `//@` directive line(s).
- Compile flags observed:
- `//@ compile-flags: -Copt-level=3 -C no-prepopulate-passes`
- `//@[aarch64-linux] compile-flags: --target aarch64-unknown-linux-gnu`
- `//@[aarch64-darwin] compile-flags: --target aarch64-apple-darwin`
- `//@[wasm32-wasip1] compile-flags: --target wasm32-wasip1`
- Revision/target gating observed:
- `//@ revisions: aarch64-linux aarch64-darwin wasm32-wasip1`
- `//@[aarch64-linux] compile-flags: --target aarch64-unknown-linux-gnu`
- `//@[aarch64-linux] needs-llvm-components: aarch64`
- `//@[aarch64-darwin] compile-flags: --target aarch64-apple-darwin`
- `//@[aarch64-darwin] needs-llvm-components: aarch64`
- `//@[wasm32-wasip1] compile-flags: --target wasm32-wasip1`
- `//@[wasm32-wasip1] needs-llvm-components: webassembly`
- Availability gates observed:
- `//@[aarch64-linux] needs-llvm-components: aarch64`
- `//@[aarch64-darwin] needs-llvm-components: aarch64`
- `//@[wasm32-wasip1] needs-llvm-components: webassembly`
- FileCheck/assertion comments: 8 relevant line(s); these are the primary regression signal for this codegen test.
- No runtime execution signal is expected unless the directives say otherwise; success is normally compile plus exact IR/assembly matching.
