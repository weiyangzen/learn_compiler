# Research: sources/rust-clippy/tests/ui/while_let_on_iterator.rs

## Purpose
Extensive coverage for converting `while let Some(..) = iter.next()` loops into `for` loops when safe.

## Important APIs/Data Structures
Primary lint: `clippy::while_let_on_iterator`. Uses ranges, arrays, windows, `HashSet`, nested loops, iterator fields, custom iterator structs, closures, traits, labels, deref wrappers, and `by_ref` scenarios.

## Control Flow
The file is organized by base cases and regression issue functions. Marked loops are safe to convert; controls cover extra `next` calls, iterator reassignment, refutable patterns, generated iterators, self borrowing, closures, and field access.

## Dependencies
Depends on iterator traits, borrow checking semantics, pattern refutability, deref adjustments, and Clippy UI comments.

## Integration Points
Exercises suggestion construction for reborrowed iterators, nested derefs, trait methods, closures, labels, and use-after-loop cases.

## Risks
A wrong rewrite can consume the iterator differently, lose `&mut` reborrowing, or reject refutable patterns that `for` cannot express.

## Test/Build Signals
Expected diagnostics are annotated through the file; compile success of controls is equally important.
