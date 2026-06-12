# Research: sources/rust/tests/ui/repeat-expr/copy-check-deferred-after-fallback.rs

## Purpose
This negative UI test covers array repeat expression checking for `copy check deferred after fallback`. It checks how `[value; count]` handles const counts, Copy requirements, fallback/inference timing, side effects, and diagnostics for malformed repeat counts.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `Foo`, fn `clone`, trait `Trait`, const/static `N`, fn `tie_and_make_goal`, fn `main`. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 51 physical lines, 42 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 1 inline diagnostic marker lines. Representative code fragments: `use std::marker::PhantomData;`; `struct Foo<T>(PhantomData<T>);`; `impl Clone for Foo<u32> {`; `fn clone(&self) -> Self {`; `Foo(PhantomData)`; `}`.

## Control Flow
The file uses `main` as the primary test entry point. One or more `impl` blocks connect declarations to methods, trait implementations, or inherent associated items. Trait definitions or bounds participate in the checked flow. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `use std::marker::PhantomData`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/repeat-expr` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/repeat-expr/copy-check-deferred-after-fallback.rs`.

## Risks
Risk centers on delayed type inference for repeat counts and Copy/drop obligations; changes can accidentally force eager obligations, miss side effects, or alter diagnostics for non-usize counts. The file has 1 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
No special compile directives are visible; it relies on the default Rust UI test harness behavior for this file. Expected diagnostics include: `ERROR: type annotations needed for [Foo<{integer}>; _]`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
