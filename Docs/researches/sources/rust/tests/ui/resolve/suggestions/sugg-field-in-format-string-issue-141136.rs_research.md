# Research: sources/rust/tests/ui/resolve/suggestions/sugg-field-in-format-string-issue-141136.rs

## Purpose
This negative UI test covers Rust name resolution for `sugg field in format string issue 141136`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `Foo`, fn `foo`, fn `main`. Main semantic features: array repeat expressions. The source is small and purpose-built: 16 physical lines, 14 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 6 inline diagnostic marker lines. Representative code fragments: `struct Foo {`; `x: i32`; `}`; `impl Foo {`; `fn foo(&self) {`; `let _ = format!("{x}");`.

## Control Flow
The file uses `main` as the primary test entry point. One or more `impl` blocks connect declarations to methods, trait implementations, or inherent associated items. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve/suggestions` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/suggestions/sugg-field-in-format-string-issue-141136.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 2 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
No special compile directives are visible; it relies on the default Rust UI test harness behavior for this file. Expected diagnostics include: `ERROR cannot find value x in this scope [E0425]`; `ERROR invalid format string: expected }, found x`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
