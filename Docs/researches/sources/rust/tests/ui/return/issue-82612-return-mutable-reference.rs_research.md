# Research: sources/rust/tests/ui/return/issue-82612-return-mutable-reference.rs

## Purpose
This negative UI test covers return expression diagnostics for `issue 82612 return mutable reference`. It isolates where `return` is legal, how return type inference is reported, and which suggestions should or should not cross item boundaries.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: trait `SparseSetIndex`, fn `sparse_set_index`, struct `SparseArray`, fn `get_or_insert_with`, fn `main`. Main semantic features: associated types/projections, name resolution and imports. The source is small and purpose-built: 24 physical lines, 20 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 1 inline diagnostic marker lines. Representative code fragments: `use std::marker::PhantomData;`; `pub trait SparseSetIndex {`; `fn sparse_set_index(&self) -> usize;`; `}`; `pub struct SparseArray<I, V = I> {`; `values: Vec<Option<V>>,`.

## Control Flow
The file uses `main` as the primary test entry point. One or more `impl` blocks connect declarations to methods, trait implementations, or inherent associated items. Trait definitions or bounds participate in the checked flow. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `use std::marker::PhantomData`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/return` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/return/issue-82612-return-mutable-reference.rs`.

## Risks
Risk is in expression classification around item boundaries and return type inference; diagnostics must not suggest fixes that cross const, enum, or function contexts incorrectly. The file has 1 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
No special compile directives are visible; it relies on the default Rust UI test harness behavior for this file. Expected diagnostics include: `ERROR mismatched types`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
