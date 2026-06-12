# Research: sources/rustfmt/src/parse/session.rs

## Purpose
This file wraps rustc's `ParseSess` and diagnostic context for rustfmt. It controls source maps, ignored-path diagnostics, parse-error reset behavior, and common span-to-source utilities.

## Important APIs/Data Structures
`ParseSess` owns `RawParseSess`, `IgnorePathSet`, and an atomic reset flag. `SilentOnIgnoredFilesEmitter` filters diagnostics based on ignored file paths while forwarding non-ignorable errors. `default_dcx` builds the diagnostic context. `ParseSess` exposes path resolution, original snippets, source filenames, line lookup, snippet providers, and error-state helpers.

## Control Flow
`ParseSess::new` builds the ignore set, source map, diagnostic emitter, and raw parse session. The custom emitter marks ignored recoverable errors as resettable and suppresses them, but forwards fatal or non-ignored diagnostics. Public helpers delegate to rustc source map and module path APIs.

## Dependencies
It depends on rustc diagnostics, source-map/session APIs, atomics, ignore path matching, config color/show-parse-errors settings, line range utilities, and `SnippetProvider`.

## Integration Points
`parser.rs` uses parse sessions for parser construction and error reset. `modules.rs` uses default module path resolution and file-parsed checks. Formatting code uses snippet providers, filename lookups, original snippets, and line ranges.

## Risks
Diagnostic filtering is high risk: fatal errors must never be hidden, while ignored recoverable parse errors must not poison the session. Source-file lookup assumes spans are valid and source text is available. `lookup_line_range` unwraps line lookups and debug-asserts same-file spans.

## Test/Build Signals
The file contains tests for fatal ignored-file errors, recoverable ignored-file errors, recoverable non-ignored errors, and mixed diagnostics. Additional signals include color configuration, module path fallback, stdin original snippets, and line range lookups.
