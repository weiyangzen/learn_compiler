# Research: sources/rust/tests/ui/coercion/leak_check_fndef_lub_deadcode_breakage.rs

## Purpose
This source is a focused Rust UI regression for type coercion, unsizing, reborrow, and least-upper-bound behavior. It targets leak check fndef lub deadcode breakage, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `foo`, `fndef_lub_leak_check`, `main`. Macros: `lub`. Compiler-facing constructs include `mutability-sensitive coercions`, `function item or pointer coercions`, `least-upper-bound coercions`.

## Control Flow
The test enters through `main`; then lets expression typing attempt coercions at argument, return, assignment, array, or LUB sites; then expects 1 error annotation(s) and 0 warning annotation(s) to match rustc output.

## Dependencies
Unsafe-sensitive code appears 1 time(s).

## Integration Points
This file integrates with Rust compiletest as a UI fixture for type coercion, unsizing, reborrow, and least-upper-bound behavior. Compiletest directives steer the harness with `normalize-stderr: "32 bits" -> "64 bits"`. Coercion integration points include expected-type propagation, autoderef/autoref, unsizing, trait object normalization, and LUB computation.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates. Coercion behavior is affected by expected-type propagation order and may change when inference fallback or trait object rules change.

## Test/Build Signals
Inline annotations request 1 error(s), 0 warning(s), and 0 note/help marker(s).
