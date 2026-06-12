# Research: sources/rust/library/test/src/formatters/json.rs

## Purpose
Implements newline-delimited JSON output for test discovery, execution events, benchmark results, suite summaries, and doctest timing reports.

## Important APIs/data structures
`JsonFormatter<T>` wraps `OutputLocation<T>`. `EscapedString<S>` provides JSON string escaping for control characters, quotes, and backslashes.

## Control flow
Each formatter method writes one JSON object per line. Results include stdout only for failures or when `display_output` is set. Benchmarks use a separate `bench` object with median, deviation, and optional MiB/s.

## Dependencies
Depends on `OutputFormatter`, console state, `TestResult`, time types, and `TestDesc`.

## Integration points
Selected by `console::get_formatter` for `--format=json`, gated as unstable in `cli.rs`.

## Risks
JSON is assembled manually, so every interpolated field must be escaped. `ignore_message` in discovery is inserted without `EscapedString`, which is a risk if messages contain JSON-special characters.

## Test/build signals
Build checks trait completeness. Runtime validation should parse emitted lines as JSON for discovered, started, result, timeout, and suite events.
