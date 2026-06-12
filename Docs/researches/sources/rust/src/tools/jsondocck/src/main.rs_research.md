# Research: sources/rust/src/tools/jsondocck/src/main.rs

## Purpose

Implements the `jsondocck` CLI: parse directives from a source template, run them against rustdoc JSON, and report failures.

## Important APIs/Data Structures

`LINE_PATTERN` recognizes `//@` directives with optional `!`, directive name, and arguments. `DEPRECATED_LINE_PATTERN` catches legacy `// @`. `get_directives` returns parsed `Directive` values or reports invalid directive syntax.

## Control Flow

Main parses config, builds a `Cache`, extracts directives from the template, runs each directive, collects failures, prints failures with line numbers, and exits success or failure. Directive extraction uses `shlex::split` for quoted arguments and ignores unknown directive names for compiletest compatibility.

## Dependencies

Depends on `regex`, `shlex`, `fs`, `std::process::ExitCode`, and local `cache`, `config`, `directive`, and `error` modules.

## Integration Points

Used in rustdoc JSON tests alongside compiletest-style source files. It shares the `//@` prefix convention while ignoring directives it does not own.

## Risks

Regex syntax and directive parsing are sensitive to whitespace conventions. Deprecated syntax is a hard error. Unknown directives are silently ignored to let compiletest handle them.

## Test/Build Signals

Signals include invalid directive messages, directive failure reports, and process exit status. Useful tests should exercise parsing, deprecated syntax, shell quoting, ignored directives, and failure aggregation.
