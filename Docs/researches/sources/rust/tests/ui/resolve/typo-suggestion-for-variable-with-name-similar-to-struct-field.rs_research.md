# Research: sources/rust/tests/ui/resolve/typo-suggestion-for-variable-with-name-similar-to-struct-field.rs

## Purpose
This negative UI test covers Rust name resolution for `typo suggestion for variable with name similar to struct field`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `A`, fn `new`, fn `do_something`, fn `self_is_available`, trait `B`, const/static `BAR`, type `Baz`, fn `bar`, fn `baz`, fn `bah`, fn `ba`, const/static `BARR`, type `Bar`, fn `main`. Main semantic features: associated types/projections, array repeat expressions. The source is small and purpose-built: 46 physical lines, 39 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 7 inline diagnostic marker lines. Representative code fragments: `struct A {`; `config: String,`; `}`; `impl A {`; `fn new(cofig: String) -> Self {`; `Self { config }`.

## Control Flow
The file uses `main` as the primary test entry point. One or more `impl` blocks connect declarations to methods, trait implementations, or inherent associated items. Trait definitions or bounds participate in the checked flow. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/typo-suggestion-for-variable-with-name-similar-to-struct-field.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 5 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
No special compile directives are visible; it relies on the default Rust UI test harness behavior for this file. Expected diagnostics include: `ERROR cannot find value config in this scope`; `ERROR cannot find function baz`; `ERROR cannot find value bah`; `ERROR cannot find value BAR in this scope`; `ERROR cannot find type Baz in this scope`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
