# Research: sources/rust/tests/ui/abi/numbers-arithmetic/return-float.rs

## Purpose
This ABI UI test focuses on `return float`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "Test that floats (in particular signalling NaNs) are losslessly returned from functions." "FIXME(#114479): LLVM miscompiles loading and storing `f32` and `f64` when SSE is disabled on" Compiletest directives include `run-pass`, `compile-flags: -Copt-level=0`.

## Important APIs/Data Structures
- function `fn main()`
- function `fn identity<T>(x: T) -> T`
- attributes include `#[inline(never)]`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `let bits_f32 = std::hint::black_box([`; `assert_eq!(identity(f32::from_bits(bits)).to_bits(), bits);`; `assert_eq!(identity((f32::from_bits(bits), 42)).0.to_bits(), bits);`; `assert_eq!(identity((42, f32::from_bits(bits))).1.to_bits(), bits);`; `assert_eq!((a.to_bits(), b.to_bits()), (bits, bits));`; `let bits_f64 = std::hint::black_box([`; `assert_eq!(identity(f64::from_bits(bits)).to_bits(), bits);`

## Dependencies
- compiletest directive `compile-flags: -Copt-level=0`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- The main risk is overfitting to current diagnostic text or lowering behavior rather than the semantic property named by the test.

## Test/Build Signals
- Primary test signals: `run-pass`; `compile-flags: -Copt-level=0`
- A successful run with no assertion failure or unexpected output is the key signal.
- The source has 61 line(s), keeping the regression surface compact and reviewable.
