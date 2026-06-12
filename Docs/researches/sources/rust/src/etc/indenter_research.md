# Research: sources/rust/src/etc/indenter

## Purpose

This small Python filter indents and prefixes lines based on Rust trace markers in stdin. It appears intended for making nested `rust: ~">>` and `rust: ~"<<"` trace output easier to read by tracking an indentation depth.

## Important APIs/Data Structures

- `indent` stores the current nesting level.
- `more_re = re.compile(r"^rust: ~\">>")` detects lines that increase indentation.
- `less_re = re.compile(r"^rust: ~\"<<")` detects lines that decrease indentation after printing.
- Input is read line by line from `sys.stdin`.
- Output format is `"%03d %s%s"`, producing a zero-padded indentation level, indentation spaces, and the stripped input line.

## Control Flow

The script loops until `readline()` returns an empty string. For each line, it increments `indent` before printing if the line matches the enter marker. It then prints the current indent level and text. If the line matches the exit marker, it decrements `indent` after printing.

This means entry marker lines are displayed at the deeper level they introduce, while exit marker lines are displayed before the level is reduced.

## Dependencies

- Python runtime selected by `/usr/bin/env python`.
- Standard library modules `re` and `sys`.
- Input trace format containing the exact marker prefixes.

## Integration Points

- Used as a command-line pipeline filter for Rust debug or trace logs.
- Does not import or call any Rust project modules.
- Can be composed with other shell tools because it reads stdin and writes stdout.

## Risks

- If exit markers outnumber entry markers, `indent` can become negative.
- The marker regexes are exact and only match at the start of a line.
- `line.strip()` removes all leading and trailing whitespace from the original trace line, which may discard meaningful formatting.
- There is no argument parsing, help, or validation.

## Test/Build Signals

- Smoke validation is piping a short trace with matching enter and exit markers into the script and checking numeric indentation.
- There is no build-system integration in the file.
- Useful edge tests include unmatched exit markers, nested markers, and ordinary lines between markers.
