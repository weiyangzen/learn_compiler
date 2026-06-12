# Research: sources/rust/tests/ui/privacy/unnameable_types.rs

## Purpose
Rust UI test for privacy checking, visibility reachability, or private-in-public diagnostics; expected diagnostics exercise `pub struct PubStruct(pub i32); //ERROR struct...`, `pub enum PubE { //ERROR enum `PubE` is reachable but...`, `pub trait PubTr { //ERROR trait `PubTr` is reachable...`. The file has 28 line(s) and 637 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `f`, `main`
- structs: `PubStruct`
- enums: `PubE`
- traits: `PubTr`, `Unnameable`
- modules: `m`
- crate attributes: `deny(unnameable_types)`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.
- `main` is the terminal entry point and usually instantiates or calls the tested items so access checks occur outside their defining scope.

## Dependencies
- No explicit `extern crate`, `use`, `aux-build`, or compile flag dependencies were detected inside this listed file.

## Integration Points
- Integrates with rustc UI privacy tests and expected stderr annotations for visibility, reachability, private fields, private methods, or dependency privacy.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `pub struct PubStruct(pub i32); //ERROR struct `PubStruct` is reachable but cannot be named`; `pub enum PubE { //ERROR enum `PubE` is reachable but cannot be named`; `pub trait PubTr { //ERROR trait `PubTr` is reachable but cannot be named`.
