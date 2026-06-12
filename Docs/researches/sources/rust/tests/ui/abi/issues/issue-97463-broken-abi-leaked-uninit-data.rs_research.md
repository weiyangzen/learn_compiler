# Research: sources/rust/tests/ui/abi/issues/issue-97463-broken-abi-leaked-uninit-data.rs

## Purpose
This ABI UI test focuses on `issue 97463 broken abi leaked uninit data`: accepted ABIs, rejected ABI strings/signatures, FFI call or return layout, target-specific calling-convention gates, or runtime behavior at the Rust/external boundary. Source comments describe: "uncommenting this block of code makes the bug go away on pnkfelix's machine." "(But observing via `dbg!` doesn't hide the bug. At least sometimes.)" Compiletest directives include `run-pass`.

## Important APIs/Data Structures
- foreign block `extern "C"`
- function `pub fn issue_97463_leak_uninit_data(a: u32, b: u32, c: u32) -> u16`
- function `fn main()`
- const item `const C1: usize`
- const item `const C2: usize`
- ABI strings exercised: `C`
- attributes include `#[link(name = "rust_test_helpers", kind = "static")]`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `println!("{}", value);`; `println!("{}", value as usize);`; `println!("{}", usize::from(value));`; `println!("{}", (value as usize) & 0xFFFF);`; `assert_eq!(((&(C2 as u16), &C2, &C2, &C2), (C2 as u16, C2, C2, C2)), (d, d_));`
- The file contains 1 `unsafe` occurrence(s), generally around FFI calls, ABI transmute checks, intrinsics, raw pointers, or low-level allocation hooks.

## Dependencies
- depends on target ABI lowering for `C`

## Integration Points
- Integrates parser/type checking, target feature validation, ABI classification, and where applicable LLVM/codegen execution under compiletest.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- ABI behavior can be target-specific; register classification, padding, alignment, and unsupported-call diagnostics may shift when backend or target specs change.
- Unsafe FFI or intrinsic usage must stay isolated; broadening the example can introduce undefined behavior unrelated to the intended compiler regression.

## Test/Build Signals
- Primary test signals: `run-pass`
- A successful run with no assertion failure or unexpected output is the key signal.
- The source has 38 line(s), keeping the regression surface compact and reviewable.
