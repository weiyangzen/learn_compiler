# Research: sources/rust/tests/ui/abi/abi-sysv64-arg-passing.rs

## Purpose
This ABI UI test focuses on `abi sysv64 arg passing`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "Checks if the "sysv64" calling convention behaves the same as the" ""C" calling convention on platforms where both should be the same" Compiletest directives include `run-pass`, `ignore-android`, `ignore-arm`, `ignore-aarch64`, `ignore-windows`, `ignore-backends: gcc`.

## Important APIs/Data Structures
- struct `pub struct TwoU8s`
- struct `pub struct TwoU16s`
- struct `pub struct TwoU32s`
- struct `pub struct TwoU64s`
- struct `pub struct ManyInts`
- struct `pub struct Empty`
- struct `pub struct S`
- struct `pub struct Quad`
- struct `pub struct QuadFloats`
- struct `pub struct Floats`
- enum `pub enum U8TaggedEnumOptionU64U64`
- enum `pub enum U8TaggedEnumOptionU64`
- ABI strings exercised: `sysv64`
- import `use std::ptr`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `assert!(x == -1);`; `assert_eq!(22, rust_dbg_extern_identity_u8(22));`; `assert_eq!(22, rust_dbg_extern_identity_u32(22));`; `assert_eq!(22, rust_dbg_extern_identity_u64(22));`; `assert_eq!(22.0_f64, rust_dbg_extern_identity_double(22.0_f64));`; `assert_eq!(x, y);`; `assert_eq!(y.one, 10);`
- The file contains 28 `unsafe` occurrence(s), generally around FFI calls, ABI transmute checks, intrinsics, raw pointers, or low-level allocation hooks.

## Dependencies
- compiletest directive `ignore-android`
- compiletest directive `ignore-arm`
- compiletest directive `ignore-aarch64`
- compiletest directive `ignore-windows`
- compiletest directive `ignore-backends: gcc`
- imports `use std::ptr`
- imports `use tests::*`
- depends on target ABI lowering for `sysv64`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Unsafe FFI or intrinsic usage must stay isolated; broadening the example can introduce undefined behavior unrelated to the intended compiler regression.

## Test/Build Signals
- Primary test signals: `run-pass`; `ignore-android`; `ignore-arm`; `ignore-aarch64`; `ignore-windows`; `ignore-backends: gcc`
- A successful run with no assertion failure or unexpected output is the key signal.
- The source has 450 line(s), keeping the regression surface compact and reviewable.
