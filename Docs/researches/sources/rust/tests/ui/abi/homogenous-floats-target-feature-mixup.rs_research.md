# Research: sources/rust/tests/ui/abi/homogenous-floats-target-feature-mixup.rs

## Purpose
This ABI UI test focuses on `homogenous floats target feature mixup`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "This test check that even if we mixup target feature of function with homogenous floats," "the abi is sound and still produce the right answer." Compiletest directives include `run-pass`, `needs-subprocess`, `ignore-backends: gcc`, `ignore-i586 (no SSE2)`.

## Important APIs/Data Structures
- function `fn main()`
- function `fn is_sigill(status: ExitStatus) -> bool`
- struct `struct f32x2`
- struct `struct f32x4`
- struct `struct f32x8`
- function `pub fn main(level: &str)`
- function `unsafe fn main_normal(level: &str)`
- function `unsafe fn main_sse(level: &str)`
- function `unsafe fn main_avx(level: &str)`
- function `unsafe fn main_avx512(level: &str)`
- function `unsafe fn id_sse_128(a: f32x2) -> f32x2`
- function `unsafe fn id_sse_256(a: f32x4) -> f32x4`
- import `use std::process::{Command, ExitStatus}`
- import `use std::env`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `println!("success with {}", level);`; `println!("sigill with {}, assuming spurious", level);`; `panic!("invalid status at {}: {}", level, status);`; `assert_eq!(id_sse_128(m128), m128);`; `assert_eq!(id_sse_256(m256), m256);`; `assert_eq!(id_sse_512(m512), m512);`; `assert_eq!(id_avx_128(m128), m128);`
- The file contains 16 `unsafe` occurrence(s), generally around FFI calls, ABI transmute checks, intrinsics, raw pointers, or low-level allocation hooks.

## Dependencies
- compiletest directive `needs-subprocess`
- compiletest directive `ignore-backends: gcc`
- compiletest directive `ignore-i586 (no SSE2)`
- imports `use std::process::{Command, ExitStatus}`
- imports `use std::env`
- imports `use std::os::unix::prelude::*`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- Unsafe FFI or intrinsic usage must stay isolated; broadening the example can introduce undefined behavior unrelated to the intended compiler regression.

## Test/Build Signals
- Primary test signals: `run-pass`; `needs-subprocess`; `ignore-backends: gcc`; `ignore-i586 (no SSE2)`
- A successful run with no assertion failure or unexpected output is the key signal.
- The source has 181 line(s), keeping the regression surface compact and reviewable.
