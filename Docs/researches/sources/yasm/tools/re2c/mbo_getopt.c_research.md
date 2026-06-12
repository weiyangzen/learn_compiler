# Research: sources/yasm/tools/re2c/mbo_getopt.c

## Purpose
`mbo_getopt.c` implements a small getopt-like parser supporting short options, long options, grouped short flags, optional argument extraction for required-argument options, and controlled error reporting.

## Important APIs/Data Structures
- `mbo_getopt()` is the public parser.
- Static `optchr` and `dash` preserve scan position across calls.
- `mbo_opt_error()` formats option errors and returns `'?'`.
- Error kinds include colon misuse, option not found, and missing argument.

## Control Flow
Each call examines `argv[*optind]`, stops at non-options or bare `-`, recognizes long options after `--`, searches the option table, extracts required parameters either inline or from the next argv entry, advances indices, and returns the matched option character or `EOF`.

## Dependencies
It depends on `mbo_getopt.h`, C stdio/string/assert/stdlib headers, and a sentinel option table entry whose `opt_char` is `'-'`.

## Integration Points
`main.c` uses this function to parse re2c command-line options and set generator globals.

## Risks
The static parser state means separate parses in one process are not independent. Long option handling treats unknown `--name` as end-of-options after scanning to the sentinel, which may surprise callers. The parser does not implement `--option=value` explicitly beyond suffix extraction based on `arg_start`.

## Test/Build Signals
Unit-style signals include grouped short flags, required-argument options with separated and attached values, long options, bare `--`, bare `-` input, unknown options, and missing arguments.
