# Research: sources/meson/test cases/failing/39 custom target plainname many inputs/test.json

## Purpose
Defines harness expectations for `39 custom target plainname many inputs` in a negative Meson configuration test.

## Important APIs/Data Structures
Top-level JSON key(s): `stdout`. Output matchers or harness fields: `stdout`.

## Control Flow
The Meson test harness reads this metadata after configure/build execution and compares recorded fields against the case outcome. The most visible expectation is: test cases/failing/39 custom target plainname many inputs/meson.build:5:0: ERROR: custom_target: output cannot contain "@PLAINNAME@" or "@BASENAME@" when there is more than one input (we can't know which to use).

## Dependencies
Depends on Meson's test-case driver, JSON parsing, and the companion files in the same test-case directory.

## Integration Points
Integrated by Meson's test runner for the `39 custom target plainname many inputs` case and paired with the adjacent build/source files.

## Risks
Expected-output lines are tightly coupled to diagnostics; wording, path formatting, or line-number changes in Meson can require fixture updates.

## Test/Build Signals
A useful signal is that the harness consumes this file without schema errors and the configured stdout/stderr or install checks match the expected result.
