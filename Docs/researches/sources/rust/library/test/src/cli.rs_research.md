# Research: sources/rust/library/test/src/cli.rs

## Purpose
Parses libtest command-line arguments and environment-derived options into `TestOpts`.

## Important APIs/data structures
`TestOpts` stores filters, skip filters, list/bench/test mode, ignored-test mode, color, output format, shuffle seed, thread count, time options, fail-fast, and caller-supplied `Options`. Public entry point is `parse_opts`.

## Control flow
`parse_opts` builds `getopts` option groups, handles `--help`, then calls `parse_opts_impl`. Parsing validates unstable options through `-Z unstable-options`, derives nightly status from `enable_unstable_features` or `RUSTC_BOOTSTRAP`, and reads environment variables for capture, shuffle, seed, and thread behavior.

## Dependencies
Depends on `getopts`, `Options`, `OutputFormat`, `RunIgnored`, `ColorConfig`, `TestTimeOptions`, terminal detection, and environment variables.

## Integration points
`lib.rs::test_main_inner` calls `parse_opts`; console and runner code consume `TestOpts`.

## Risks
Unstable option gating must stay aligned with rustc policy. Environment parsing panics for invalid shuffle seed or test time variables. `--include-ignored` and `--ignored` are mutually exclusive.

## Test/build signals
`src/tests.rs` covers ignored flags, output flags, include-ignored behavior, filters, and shuffle options.
