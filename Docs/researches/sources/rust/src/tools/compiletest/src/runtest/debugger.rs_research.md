# Research: sources/rust/src/tools/compiletest/src/runtest/debugger.rs

## Purpose
This file parses debugger-specific directives from debuginfo tests and checks debugger output against ordered expectations. It is debugger-agnostic support used by the CDB, GDB, and LLDB runners.

## Important APIs/Data Structures
- `DebuggerCommands` stores debugger commands, breakpoint source lines, check patterns, source file, and optional revision.
- `DebuggerCommands::parse_from(file, debugger_prefix, test_revision)` extracts `<prefix>-command`, `<prefix>-check`, and `#break` markers.
- `DebuggerCommands::check_output` validates that check patterns appear in debugger stdout in order.
- `check_single_line` implements the `[...]` wildcard fragment matching syntax.

## Control Flow
Parsing scans the source file line by line with compiletest directive parsing. Lines containing `#break` become breakpoint line numbers. Revision-filtered command and check directives are collected by debugger prefix. Output checking walks expected check lines against debugger stdout from the last match onward, collecting found and missing patterns for a detailed error message.

## Dependencies
The module depends on `camino`, `std::fs::File`, buffered I/O, `std::fmt::Write`, and directive helpers `LineNumber` and `line_directive`. It consumes `ProcRes` from the main runner.

## Integration Points
`debuginfo.rs` uses this parser for `cdb`, `gdb`, and `lldb` command/check directives. Breakpoint lines are converted into debugger-specific script syntax by the caller.

## Risks
- Matching is stdout-only; debugger stderr is reported elsewhere but not searched for check lines.
- The wildcard language is intentionally simple and can produce false positives if fragments are too broad.
- `#break` detection is substring-based and ignores directive parsing, so accidental occurrences in code/comments can create breakpoints.

## Test/Build Signals
The main signal is debuginfo test success: debugger scripts run and every check directive is found in order. Failure messages list missing directives and any successfully matched subset.
