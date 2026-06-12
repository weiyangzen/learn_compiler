# Research: sources/rust/src/tools/rustfmt/src/formatting.rs

## Purpose

This file contains rustfmt's high-level formatting pipeline. It validates configuration, parses input into a crate, resolves modules, skips ignored or generated files, runs `FmtVisitor` per module/file, applies final line-level checks and newline conversion, writes or records formatted output, and accumulates a `FormatReport`.

## Important APIs/Data Structures

- `SourceFile` and `FileRecord`: formatted file output collected as `(FileName, String)`.
- `Session::format_input_inner`: main session entrypoint for formatting input.
- `format_project`: project/crate-level driver for parsing, module resolution, and per-file formatting.
- `should_skip_module`: skip decision for `#[rustfmt::skip]`, `skip_children`, ignore paths, and generated files.
- `FormatContext<'a, T>`: holds crate, report, parse session, config, and a formatting output handler.
- `FormatHandler`: trait abstracting how formatted files are handled.
- `FormattingError`: line-level diagnostic record used by reports and the report formatter.
- `FormatErrorMap`: map of `FileName` to line-level formatting errors.
- `ReportedErrors`: aggregate status flags for operational, parsing, formatting, macro, check, diff, and unformatted-code failures.
- `Timer`: parse/format phase timing state machine.
- `format_lines` and `FormatLines`: final character/line scanner for trailing whitespace, line overflow, CR stripping, and trailing newline cleanup.

## Control Flow

`Session::format_input_inner` first checks version requirements and creates a rustc span session. If formatting is globally disabled, stdin is echoed back and file input produces an empty report. Otherwise it clones config, calls `format_project`, then merges report status into the session's accumulated errors.

`format_project` creates a `ParseSess`, checks whether the main file is ignored under `skip_children`, parses the crate, and returns a parse-error report if parsing fails. It then creates `FormatContext`, resolves modules via `modules::ModResolver`, filters modules through `should_skip_module`, silences later parser emissions, and formats each remaining module. Stdin input with a skipped root module is echoed back.

`FormatContext::format_file` creates a `FmtVisitor`, initializes skip context and positions, formats the module, appends a final newline, runs `format_lines`, applies configured newline style, records macro rewrite failures and skipped ranges, then delegates output to `FormatHandler`.

The `Session` implementation of `FormatHandler` writes formatted content through `source_file::write_file` when output is configured, records diffs in the report, wraps IO errors with the path, and always stores `(path, result)` in `session.source_file`.

`FormatLines` scans the formatted text with `CharClasses`, ignores carriage returns, tracks line length including tab width, reports trailing whitespace and overlong lines according to config, skips `#[rustfmt::skip]` ranges, and truncates excess final blank lines.

## Dependencies

Key dependencies include `Config`, `FileName`, `Verbosity`, `Input`, `Session`, `FormatReport`, `ErrorKind`, `ParseSess`, `Parser`, `Module`, `modules::ModResolver`, `FmtVisitor`, `source_file`, `ignore_path` through `ParseSess`, `formatting::generated::is_generated_file`, and `formatting::newline_style::apply_newline_style`.

The file also uses `rustc_ast::ast`, `rustc_span::Span`, `tracing::debug`, `std::io::Write`, and standard timing primitives.

## Integration Points

This is the primary integration point between the public rustfmt `Session` API and the lower-level formatting modules. It connects parsing, module discovery, visitor-based rewriting, final line validation, newline normalization, output emission, and reporting.

Generated-file detection is delegated to `formatting/generated.rs`. Newline conversion is delegated to `formatting/newline_style.rs`. Diagnostic display consumes `FormattingError` through `format_report_formatter.rs`.

## Risks

- Parse failures are converted into reports rather than hard errors, so callers must inspect report/session state.
- `should_skip_module` does not apply generated-file checks for stdin input, as noted by the inline FIXME.
- `FormatLines::format_len` and report formatting expect only certain `ErrorKind` variants in line-level errors.
- Line length is tracked as character count with tab expansion, not full Unicode display width.
- The final newline append and subsequent trailing-newline truncation are subtle and can affect idempotence.
- `Timer` panics if used in the wrong state, though the pipeline currently follows the expected transitions.

## Test/Build Signals

There are no local unit tests in this file. Signals come from end-to-end rustfmt formatting tests, generated-file skip tests, ignore-file behavior, stdin formatting tests, line-overflow and trailing-whitespace diagnostics, newline-style tests, and successful compilation of the parser/visitor pipeline against the current compiler AST.
