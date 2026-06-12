# Research: sources/meson/test cases/failing/40 custom target outputs not matching install_dirs/test.json

## Purpose
Defines harness expectations for `40 custom target outputs not matching install_dirs` in a negative Meson configuration test.

## Important APIs/Data Structures
Top-level JSON key(s): `installed`, `stdout`. Output matchers or harness fields: `stdout`, `installed`.

## Control Flow
The Meson test harness reads this metadata after configure/build execution and compares recorded fields against the case outcome. The most visible expectation is: ERROR: Target 'too-few-install-dirs' has 3 outputs: \['toofew.h', 'toofew.c', 'toofew.sh'\], but 2 "install_dir"s were found: \['([a-zA-Z]:)?/usr/include', False\]\..

## Dependencies
Depends on Meson's test-case driver, JSON parsing, and the companion files in the same test-case directory.

## Integration Points
Integrated by Meson's test runner for the `40 custom target outputs not matching install_dirs` case and paired with the adjacent build/source files.

## Risks
Expected-output lines are tightly coupled to diagnostics; wording, path formatting, or line-number changes in Meson can require fixture updates.

## Test/Build Signals
A useful signal is that the harness consumes this file without schema errors and the configured stdout/stderr or install checks match the expected result.
