# Research: sources/rust/src/etc/cat-and-grep.sh

## Purpose
This utility prints stdin while also checking that all requested fixed strings or regexes do, or do not, appear. It supports debugging Rust `run-make` tests where plain grep would hide command output.

## Important APIs/Data Structures
Options are `-v` for inverted matching, `-e` for extended regex, `-i` for case-insensitive matching, and `-h` for usage. It stores captured stdin in a temporary log and selects GNU `ggrep` when available.

## Control Flow
The script parses options, chooses grep flags, shifts arguments, tees stdin to stdout and the temp log with visual markers, then iterates each pattern and updates `HAS_ERROR` based on match or inverted match expectations.

## Dependencies
It depends on POSIX shell, `grep` or `ggrep`, `mktemp`, `tee`, and terminal escape support for colored diagnostics.

## Integration Points
Rust run-make tests can pipe command output through this script to retain logs while asserting expected output content.

## Risks
Temporary log cleanup depends on the EXIT trap. Regex mode and fixed-string mode have different escaping expectations, which test authors must choose correctly.

## Test/Build Signals
Signals are the printed stdout block plus exit status 0 when all expectations are met, or red diagnostic messages and exit status 1 when patterns fail.
