# Research: sources/rust/tests/ui/resolve/associated-fn-called-as-fn.rs

## Purpose
This negative UI test covers Rust name resolution for `associated fn called as fn`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `S`, fn `parse`, trait `Foo`, fn `collect_primary`, trait `Bar`, fn `main`. The source is small and purpose-built: 32 physical lines, 31 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 4 inline diagnostic marker lines. Representative code fragments: `struct S;`; `impl Foo for S {`; `fn parse(s:&str) {`; `for c in s.chars() {`; `match c {`; `'0'..='9' => collect_primary(&c),`.

## Control Flow
The file uses `main` as the primary test entry point. A `match` expression drives branch-sensitive checking. Looping code is present, so borrow scopes or name lookup are tested across repeated control-flow edges. One or more `impl` blocks connect declarations to methods, trait implementations, or inherent associated items. Trait definitions or bounds participate in the checked flow. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/associated-fn-called-as-fn.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 2 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
No special compile directives are visible; it relies on the default Rust UI test harness behavior for this file. Expected diagnostics include: `ERROR cannot find function collect_primary`; `HELP you might have meant to call the associated function`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
