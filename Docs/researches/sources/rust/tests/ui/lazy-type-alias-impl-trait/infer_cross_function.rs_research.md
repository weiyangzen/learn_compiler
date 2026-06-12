# Research: sources/rust/tests/ui/lazy-type-alias-impl-trait/infer_cross_function.rs
## Purpose
This UI test covers lazy type aliases involving `impl Trait`, opaque type inference, recursion, lifetime inference, and normalization behavior.

## Important APIs/Data Structures
Top-level declarations include fn `main`, trait `Reader`, struct `Unit`, struct `ResDwarf`, struct `Context`, struct `Range`, struct `ResUnit`, impl, fn `find_dwarf_unit`, fn `find_units`.

Key declared items:
- `fn main`
- `trait Reader`
- `struct Unit`
- `struct ResDwarf`
- `struct Context`
- `struct Range`
- `struct ResUnit`
- `impl`
- `fn find_dwarf_unit`
- `fn find_units`

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. Alias definitions are expanded or normalized when used by functions, impls, bounds, or opaque return positions, which is the critical path under test.

## Dependencies
- No explicit `use`, `extern crate`, `aux-build`, or feature dependency was found in this source file.

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to name resolution, type alias normalization, opaque type collection, trait solving, and well-formedness checks.

## Risks
- the main risk is losing the exact compiler phase that currently triggers this regression test.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. No inline `ERROR` markers were found in the listed source, suggesting a pass-style test or diagnostics captured externally by harness mode. The file uses Rust UI annotation comments, so span placement is part of the build signal.
