# Research: sources/rust/tests/ui/abi/struct-enums/struct-return.rs

## Purpose
This ABI UI test focuses on `struct return`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Compiletest directives include `run-pass`, `ignore-backends: gcc`.

## Important APIs/Data Structures
- struct `pub struct Quad`
- struct `pub struct Floats`
- struct `pub struct CharCharDouble`
- struct `pub struct CharCharFloat`
- foreign block `extern "C"`
- function `pub fn rust_dbg_abi_1(q: Quad) -> Quad`
- function `pub fn rust_dbg_abi_2(f: Floats) -> Floats`
- function `pub fn rust_dbg_abi_3(a: CharCharDouble) -> CharCharDouble`
- function `pub fn rust_dbg_abi_4(a: CharCharFloat) -> CharCharFloat`
- function `fn test1()`
- function `fn test2()`
- function `fn test3()`
- ABI strings exercised: `C`
- import `use super::{CharCharDouble, CharCharFloat, Floats, Quad}`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `println!("a: {:x}", qq.a as usize);`; `println!("b: {:x}", qq.b as usize);`; `println!("c: {:x}", qq.c as usize);`; `println!("d: {:x}", qq.d as usize);`; `assert_eq!(qq.a, q.c + 1);`; `assert_eq!(qq.b, q.d - 1);`; `assert_eq!(qq.c, q.a + 1);`
- The file contains 4 `unsafe` occurrence(s), generally around FFI calls, ABI transmute checks, intrinsics, raw pointers, or low-level allocation hooks.

## Dependencies
- compiletest directive `ignore-backends: gcc`
- imports `use super::{CharCharDouble, CharCharFloat, Floats, Quad}`
- depends on target ABI lowering for `C`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Unsafe FFI or intrinsic usage must stay isolated; broadening the example can introduce undefined behavior unrelated to the intended compiler regression.

## Test/Build Signals
- Primary test signals: `run-pass`; `ignore-backends: gcc`
- A successful run with no assertion failure or unexpected output is the key signal.
- The source has 123 line(s), keeping the regression surface compact and reviewable.
