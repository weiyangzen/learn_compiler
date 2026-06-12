# Research: sources/rust/tests/ui/resolve/incorrect-self-res.rs

## Purpose
This negative UI test covers Rust name resolution for `incorrect self res`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `module`, fn `test`, fn `trait_`, trait `Self`, fn `main`. Main semantic features: name resolution and imports. The source is small and purpose-built: 17 physical lines, 15 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 4 inline diagnostic marker lines. Representative code fragments: `fn module() {`; `fn test(&mut self) {`; `}`; `mod Self {}`; `}`; `fn trait_() {`.

## Control Flow
The file uses `main` as the primary test entry point. Trait definitions or bounds participate in the checked flow. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `mod Self {}`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/incorrect-self-res.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 2 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
No special compile directives are visible; it relies on the default Rust UI test harness behavior for this file. Expected diagnostics include: `ERROR self parameter is only allowed in associated functions`; `ERROR expected identifier, found keyword Self`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
