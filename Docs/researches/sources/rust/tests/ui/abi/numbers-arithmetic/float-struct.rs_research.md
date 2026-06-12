# Research: sources/rust/tests/ui/abi/numbers-arithmetic/float-struct.rs

## Purpose
This ABI UI test focuses on `float struct`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Compiletest directives include `run-pass`, `ignore-backends: gcc`.

## Important APIs/Data Structures
- struct `struct Regular`
- struct `struct Packed`
- struct `struct AlignedF32`
- struct `struct Aligned`
- function `extern "C" fn read<T: Copy>(x: &T) -> T`
- function `extern "C" fn write<T: Copy>(x: T, dest: &mut T)`
- function `fn check<T: Copy + PartialEq + Debug + Default>(x: T)`
- function `fn main()`
- ABI strings exercised: `C`
- import `use std::fmt::Debug`
- import `use std::hint::black_box`
- attributes include `#[repr(C)]`, `#[derive(Copy, Clone, PartialEq, Debug, Default)]`, `#[repr(C, packed)]`, `#[repr(C, align(64))]`, `#[inline(never)]`, `#[track_caller]`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `*black_box(x)`; `*dest = black_box(x)`; `assert_eq!(read(&x), x);`; `write(x, &mut out);`; `assert_eq!(out, x);`

## Dependencies
- compiletest directive `ignore-backends: gcc`
- imports `use std::fmt::Debug`
- imports `use std::hint::black_box`
- depends on target ABI lowering for `C`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.

## Test/Build Signals
- Primary test signals: `run-pass`; `ignore-backends: gcc`
- A successful run with no assertion failure or unexpected output is the key signal.
- The source has 45 line(s), keeping the regression surface compact and reviewable.
