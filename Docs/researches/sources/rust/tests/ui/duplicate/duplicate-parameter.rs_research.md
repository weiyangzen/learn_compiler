# Research: sources/rust/tests/ui/duplicate/duplicate-parameter.rs

## Purpose
This UI test checks duplicate-name handling, duplicate symbols, repeated parameters, derive interactions, or overlapping inherent impl detection. The file-specific focus is `duplicate-parameter.rs` (duplicate parameter). It carries expected diagnostics such as `ERROR identifier `a` is bound more than once in this parameter list`.

## Important APIs/Data Structures
- Functions/methods: `f`, `main`.
- Expected diagnostics: `ERROR identifier `a` is bound more than once in this parameter list`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 1 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- no explicit external dependency is visible beyond the Rust compiler UI-test harness and language items in this file.

## Integration Points
- Integrates name resolution, symbol generation, namespace collision checks, derive expansion, and inherent-impl overlap detection.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- namespace or symbol collision tests can be affected by resolver, macro expansion, or mangling changes.

## Test/Build Signals
- Expected diagnostics are part of the pass condition: 1 marker(s) are present.
- The source has 5 line(s), so review should focus on the local regression rather than broad project behavior.
