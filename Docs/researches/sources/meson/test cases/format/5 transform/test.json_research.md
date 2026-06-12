# Research: sources/meson/test cases/format/5 transform/test.json

## Purpose
Defines harness expectations for `5 transform` in a Meson source formatting test.

## Important APIs/Data Structures
Top-level JSON key(s): `matrix`. Output matchers or harness fields: `matrix`.

## Control Flow
The Meson test harness reads this metadata after configure/build execution and compares recorded fields against the case outcome. The most visible expectation is: the JSON metadata does not pin a literal output line.

## Dependencies
Depends on Meson's test-case driver, JSON parsing, and the companion files in the same test-case directory.

## Integration Points
Integrated by Meson's test runner for the `5 transform` case and paired with the adjacent build/source files.

## Risks
Expected-output lines are tightly coupled to diagnostics; wording, path formatting, or line-number changes in Meson can require fixture updates.

## Test/Build Signals
A useful signal is that the harness consumes this file without schema errors and the configured stdout/stderr or install checks match the expected result.
