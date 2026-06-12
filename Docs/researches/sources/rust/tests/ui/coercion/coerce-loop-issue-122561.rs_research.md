# Research: sources/rust/tests/ui/coercion/coerce-loop-issue-122561.rs

## Purpose
This source is a focused Rust UI regression for type coercion, unsizing, reborrow, and least-upper-bound behavior. It targets coerce loop issue regression for issue 122561, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `for_infinite`, `for_finite`, `for_zero_times`, `for_never_type`, `for_single_line`, `for_in_arg`, `while_inifinite`, `while_finite`, `while_zero_times`, `while_never_type`, `loop_`, `main`. Constants/statics: `C`. Compiler-facing constructs include `mutability-sensitive coercions`, `function item or pointer coercions`, `never type coercions`.

## Control Flow
The test enters through `main`; then lets expression typing attempt coercions at argument, return, assignment, array, or LUB sites; then expects 14 error annotation(s) and 2 warning annotation(s) to match rustc output.

## Dependencies
No nonlocal Rust dependencies are visible; the file mainly depends on rustc, the standard/core prelude, and compiletest annotations.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for type coercion, unsizing, reborrow, and least-upper-bound behavior. Coercion integration points include expected-type propagation, autoderef/autoref, unsizing, trait object normalization, and LUB computation.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates. Coercion behavior is affected by expected-type propagation order and may change when inference fallback or trait object rules change.

## Test/Build Signals
Inline annotations request 14 error(s), 2 warning(s), and 0 note/help marker(s).
