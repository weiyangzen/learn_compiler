# Research: sources/rust/tests/ui/resolve/suggestions/suggest-path-instead-of-mod-dot-item.rs

## Purpose
This negative UI test covers Rust name resolution for `suggest path instead of mod dot item`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: const/static `I`, fn `f`, const/static `J`, fn `g`, fn `h1`, fn `h2`, fn `h3`, fn `h4`, fn `h5`, fn `h6`, fn `h7`, fn `h8`, macro `module`, macro `create`, fn `h9`, fn `main`. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 111 physical lines, 91 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 26 inline diagnostic marker lines. Representative code fragments: `pub mod a {`; `pub const I: i32 = 1;`; `pub fn f() -> i32 { 2 }`; `pub mod b {`; `pub const J: i32 = 3;`; `pub fn g() -> i32 { 4 }`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve/suggestions` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/suggestions/suggest-path-instead-of-mod-dot-item.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 5 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
No special compile directives are visible; it relies on the default Rust UI test harness behavior for this file. Expected diagnostics include: `ERROR expected value, found module a`; `HELP use the path separator`; `ERROR expected value, found module a::b`; `HELP a constant with a similar name exists`; `ERROR expected function, found module a::b`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
