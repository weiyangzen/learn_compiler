# Research: sources/rustfmt/src/formatting.rs

## Purpose

This file is rustfmt's high-level formatting orchestrator. It validates configuration, parses input, resolves modules, skips ignored or generated files, invokes `FmtVisitor` for each file, normalizes final line endings, writes or stores results, and records formatting diagnostics.

## Important APIs and Data Structures

- `Session::format_input_inner` is the main entry point for formatting an `Input`.
- `SourceFile` and `FileRecord` store formatted file contents as `(FileName, String)`.
- `format_project` drives parse, module resolution, per-file formatting, and timing.
- `FormatContext<'a, T>` holds the crate, report, parse session, config, and output handler.
- `FormatHandler` abstracts what happens to formatted text.
- `FormattingError`, `FormatErrorMap`, and `ReportedErrors` model formatter diagnostics and summary flags.
- `Timer` tracks parsing and formatting durations when timing is available.
- `FormatLines` performs line-level validation for trailing whitespace and width overflow.

## Control Flow

`format_input_inner` first checks version compatibility, creates a rustc span session, handles `disable_all_formatting`, and delegates to `format_project`. `format_project` builds a `ParseSess`, handles skip-child ignore rules, parses the crate, resolves modules, filters skipped/ignored/generated modules, and then formats each selected module.

For a file, `FormatContext::format_file` creates a `FmtVisitor`, seeds skip context and positions, formats the module, appends final newline when configured file-line ranges include it, runs `format_lines` for trailing whitespace and width checks, applies requested newline style, records macro and skipped-range diagnostics, and passes the result to a `FormatHandler`.

The `Session` `FormatHandler` writes output through `source_file::write_file` when an output target exists, records diffs in the report, converts write failures into path-qualified I/O errors, and always pushes the formatted source into `session.source_file`.

## Dependencies

The module depends on `rustc_ast`, `rustc_span`, `tracing`, internal newline and generated-file helpers, comment character classification, config types, module resolution, parser/session types, source file writing, utility functions, `FmtVisitor`, `Input`, `Session`, `ErrorKind`, and `FormatReport`.

## Integration Points

This is the bridge between public session APIs and lower-level formatting logic. It integrates parser output, module discovery, ignore rules, generated-file detection, visitor-based rewriting, line diagnostics, newline style conversion, output emission, and report aggregation. `FormatReportFormatter` consumes the `FormattingError` values produced here.

## Risks

The orchestration combines many policy gates: stdin behavior, `skip_children`, ignore lists, generated file settings, file-line ranges, macro formatting failures, and verbose output. Small changes can alter which files are formatted or whether errors are surfaced. `FormatLines` counts tabs using configured tab width and ignores carriage returns, so width diagnostics are approximate around unicode and special characters. Parser panic handling returns a report rather than an immediate hard error, which downstream callers must interpret correctly.

## Test and Build Signals

There are no local tests in this file, but it is exercised by nearly all rustfmt integration tests. Build-time signals include successful compilation against parser, module resolver, visitor, report, and source-file APIs. Runtime signals include populated `FormatReport` flags, diff detection, parse-error reports, line-overflow/trailing-whitespace diagnostics, and verbose timing output when configured.
