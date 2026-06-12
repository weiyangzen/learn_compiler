# Research: sources/rust/tests/ui/resolve/resolve-hint-macro.rs

## Purpose
This negative UI test covers Rust name resolution for `resolve hint macro`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `main`. Main semantic features: array repeat expressions. The source is small and purpose-built: 11 physical lines, 11 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 5 inline diagnostic marker lines. Representative code fragments: `fn main() {`; `assert_eq(1, 1);`; `assert_eq { 1, 1 };`; `assert[true];`; `}`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/resolve-hint-macro.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 4 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ run-rustfix. Expected diagnostics include: `ERROR expected function, found macro assert_eq`; `ERROR expected struct, variant or union type, found macro assert_eq`; `ERROR expected identifier, found 1`; `ERROR expected value, found macro assert`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
