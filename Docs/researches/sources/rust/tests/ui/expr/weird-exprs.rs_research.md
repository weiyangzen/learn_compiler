# Research: sources/rust/tests/ui/expr/weird-exprs.rs

## Purpose
This report covers only the listed source file. The file acts as a run-pass grab bag for unusual expression grammar, name resolution, and feature interactions.
It is a large stress/regression input with 303 source lines, so the important behavior is the aggregate compiler path it exercises rather than individual hand-written cases.

## Important APIs/Data Structures
Key source-level items detected:
- `extern crate core;`
- `fn strange() -> bool { let _x: bool = return true; }`
- `fn funny() {`
- `fn f(_x: ()) { }`
- `fn what() {`
- `fn the(x: &Cell<bool>) {`
- `fn zombiejesus() {`
- `fn notsure() {`
- `fn canttouchthis() -> usize {`
- `fn p() -> bool { true }`
- `fn angrydome() {`
- `fn evil_lincoln() { let _evil: () = println!("lincoln"); }`
- `fn dots() {`
- `fn u8(u8: u8) {`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. Runtime panic behavior is intentional and is checked by run-fail or thread-join assertions where applicable. Runtime assertions validate the expected ABI, pointer, equality, or unwinding behavior.

## Dependencies
- feature gate(s): coroutines
- extern crate core
- standard library paths via `std::`

## Integration Points
- Compiletest mode: run-pass.

## Risks
- Runtime behavior matters, so optimizer, panic strategy, target ABI, and harness settings can affect the result.
- Auxiliary crate names and output filenames must stay aligned with compiletest conventions.

## Test/Build Signals
- //@ run-pass
- #![feature(coroutines)]
- #![allow(non_camel_case_types)]
- #![allow(dead_code)]
- #![allow(redundant_semicolons)]
- #![allow(unreachable_code)]
- #![allow(unused_braces, unused_must_use, unused_parens)]
- #![allow(uncommon_codepoints, confusable_idents)]
- #![allow(unused_imports)]
- #![allow(unreachable_patterns)]
- #![recursion_limit = "256"]
- Diagnostic markers counted in source: errors/explicit error text=0, warnings=0, notes/help=0.
