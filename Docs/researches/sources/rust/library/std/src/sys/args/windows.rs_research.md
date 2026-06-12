# Research: sources/rust/library/std/src/sys/args/windows.rs

## Purpose
Implements Windows command-line parsing and command-line construction helpers for process spawning and batch execution.

## Important APIs/Data Structures
Defines `args()`, internal `parse_lp_cmd_line`, `Arg::{Regular, Raw}`, `append_arg`, `append_bat_arg`, `make_bat_command_line`, `to_user_path`, and `from_wide_to_user_path`.

## Control Flow
`args` reads `GetCommandLineW`, parses argv[0] with special executable-name rules, then parses remaining arguments using Windows C/C++ quote and backslash rules. `append_arg` serializes arguments with quote/backslash escaping. Batch helpers add `cmd.exe /e:ON /v:OFF /d /c`, quote script names, reject dangerous newlines, and escape batch-sensitive characters.

## Dependencies
Depends on Windows UTF-16 helpers, `current_exe`, path conversion, `ensure_no_nuls`, `fill_utf16_buf`, `GetFullPathNameW`, and common `Args`.

## Integration Points
Selected by `args/mod.rs` for Windows. The append helpers are used by process creation code to build command lines for normal executables and `.bat` scripts.

## Risks
Windows has no native argv array, so parser compatibility is critical. Batch escaping is security-sensitive around `%`, CR/LF, quotes, and trailing backslashes. Verbatim paths must be converted for `cmd.exe` where possible.

## Test/Build Signals
Adjacent tests exercise parser behavior against official and post-2008 examples. More tests are needed for batch reconstruction and path conversion edge cases.
