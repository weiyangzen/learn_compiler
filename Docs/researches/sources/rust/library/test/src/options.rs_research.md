# Research: sources/rust/library/test/src/options.rs

## Purpose
Defines core option enums and caller-provided options for libtest execution.

## Important APIs/data structures
Types include `BenchMode`, `ShouldPanic`, `ColorConfig`, `OutputFormat`, `RunIgnored`, `RunStrategy`, and `Options`. `Options` exposes builder-style methods `new`, `display_output`, and `panic_abort`.

## Control flow
No complex flow exists. Values are matched throughout CLI parsing, filtering, result calculation, scheduling, and formatter selection.

## Dependencies
No external dependencies beyond core language derivations.

## Integration points
Used by `cli.rs`, `lib.rs`, `bench.rs`, `test_result.rs`, `types.rs`, and formatters.

## Risks
Enum additions require exhaustive match updates across the crate. `OutputFormat` defaults to `Terse` while CLI defaults to pretty unless quiet/format says otherwise, so defaults must be interpreted in context.

## Test/build signals
Compilation catches most missing match arms. Behavioral tests in `src/tests.rs` exercise ignored tests, panic expectations, and display-output options.
