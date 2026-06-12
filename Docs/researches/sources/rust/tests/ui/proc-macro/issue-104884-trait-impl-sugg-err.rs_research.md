# Research: sources/rust/tests/ui/proc-macro/issue-104884-trait-impl-sugg-err.rs

## Purpose
Rust UI test for procedural macro expansion, token/span handling, attributes, derives, or proc_macro API behavior; expected diagnostics exercise `ERROR: the trait bound `PriorityQueue<T>: Eq` is not...`, `ERROR: can't compare `T` with `T``, `ERROR: no method named `cmp` found for struct...`. The file has 22 line(s) and 720 byte(s), so it is a focused regression fixture rather than a reusable library module.

## Important APIs/Data Structures
- functions: `main`
- structs: `PriorityQueueEntry`, `PriorityQueue`
- item attributes: `macro_use`, `derive(PartialEq, Eq, PartialOrd, Ord)`, `derive(PartialOrd, AddImpl)`

## Control Flow
- Compiletest expects the annotated diagnostics; control flow reaches privacy, resolve, macro expansion, or type-checking enough to emit those errors/warnings.
- `main` is the terminal entry point and usually instantiates or calls the tested items so access checks occur outside their defining scope.

## Dependencies
- Uses `issue_104884`, `std::collections::BinaryHeap`.

## Integration Points
- Integrates with compiletest proc-macro support, where auxiliary crates are built before the test crate and macro output is checked through expansion/type checking diagnostics.

## Risks
- Diagnostic wording, primary span placement, or privacy/reachability rules can drift and require expected-output updates.
- Cross-crate ordering and crate-name assumptions are fragile if auxiliary file names, crate types, or dependency visibility change.
- Proc-macro tests are sensitive to token spacing, span hygiene, delimiter preservation, and panic formatting.

## Test/Build Signals
- No explicit compiletest directive was found; behavior is inferred from UI annotations and default compile-fail/check behavior.
- Expected diagnostics include: `ERROR: the trait bound `PriorityQueue<T>: Eq` is not satisfied`; `ERROR: can't compare `T` with `T``; `ERROR: no method named `cmp` found for struct `BinaryHeap<PriorityQueueEntry<T>>``; `ERROR: no field `height` on type `&PriorityQueue<T>``; `ERROR: can't compare `PriorityQueue<T>` with `PriorityQueue<T>``; `ERROR: can't compare `BinaryHeap<PriorityQueueEntry<T>>` with `_``.
