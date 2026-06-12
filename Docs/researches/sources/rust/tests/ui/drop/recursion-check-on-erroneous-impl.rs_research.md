# Research: sources/rust/tests/ui/drop/recursion-check-on-erroneous-impl.rs

## Purpose
This UI test validates destructor execution, drop order, panic behavior during drop, temporary lifetime changes, or compiler handling of `Drop` implementations. The file-specific focus is `recursion-check-on-erroneous-impl.rs` (recursion check on erroneous impl). It carries expected diagnostics such as `ERROR method `drop` has a `&mut self` declaration in the trait`.

## Important APIs/Data Structures
- Types/traits/unions: `PrintOnDrop`.
- Functions/methods: `drop`, `main`.
- Impl blocks of interest: `Drop for PrintOnDrop<'_>`.
- Expected diagnostics: `ERROR method `drop` has a `&mut self` declaration in the trait`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 1 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- compile flags from the source header: `compile-flags: --emit=mir`.

## Integration Points
- Integrates MIR drop elaboration, borrow checking, destructor scheduling, panic/unwind paths, and compiletest runtime/diagnostic validation.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- drop-order regressions are often subtle because MIR cleanup blocks, temporaries, and unwind paths interact.

## Test/Build Signals
- Compiletest directives visible in the source: `compile-flags: --emit=mir`.
- Expected diagnostics are part of the pass condition: 1 marker(s) are present.
- The source has 11 line(s), so review should focus on the local regression rather than broad project behavior.
