# Research: sources/rust/tests/ui/repeat-expr/copy-inference-side-effects-are-lazy.rs

## Purpose
This negative UI test covers array repeat expression checking for `copy inference side effects are lazy`. It checks how `[value; count]` handles const counts, Copy requirements, fallback/inference timing, side effects, and diagnostics for malformed repeat counts.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `Foo`, fn `clone`, fn `extract`, const/static `N`, fn `main`. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 20 physical lines, 16 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 1 inline diagnostic marker lines. Representative code fragments: `use std::marker::PhantomData;`; `struct Foo<T>(PhantomData<T>);`; `impl Clone for Foo<u8> {`; `fn clone(&self) -> Self {`; `Foo(PhantomData)`; `}`.

## Control Flow
The file uses `main` as the primary test entry point. Looping code is present, so borrow scopes or name lookup are tested across repeated control-flow edges. One or more `impl` blocks connect declarations to methods, trait implementations, or inherent associated items. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `use std::marker::PhantomData`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/repeat-expr` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/repeat-expr/copy-inference-side-effects-are-lazy.rs`.

## Risks
Risk centers on delayed type inference for repeat counts and Copy/drop obligations; changes can accidentally force eager obligations, miss side effects, or alter diagnostics for non-usize counts. The file has 1 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
No special compile directives are visible; it relies on the default Rust UI test harness behavior for this file. Expected diagnostics include: `ERROR: type annotations needed`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
