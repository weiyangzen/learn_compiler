# Research: sources/rust/library/std/src/sys/args/windows/tests.rs

## Purpose
Tests the Windows command-line parser against empty input, word splitting, whitespace, quote behavior, Unicode, and documented C/C++ parsing examples.

## Important APIs/Data Structures
Defines helper `chk(string, parts)` that encodes a test command line as UTF-16, invokes `parse_lp_cmd_line`, and compares to expected `Vec<OsString>`. Test functions include `empty`, `single_words`, `official_examples`, `whitespace_behavior`, `genius_quotes`, and `post_2008`.

## Control Flow
Each test constructs a null-terminated UTF-16 command line and uses `TEST.EXE` as fallback executable name. Assertions compare exact parsed argument sequences.

## Dependencies
Depends on private parser internals from `windows.rs`, `WStrUnits`, and Windows `OsString` wide encoding.

## Integration Points
Runs under `#[cfg(test)] mod tests` in `windows.rs`. It protects the parser used by `std::env::args_os` on Windows.

## Risks
The tests focus on parsing, not command-line serialization or batch escaping. Expected behavior encodes specific modern Windows C/C++ argv rules.

## Test/Build Signals
Passing tests indicate compatibility for many quote/backslash cases. Failures identify parser regressions in argument splitting or argv[0] handling.
