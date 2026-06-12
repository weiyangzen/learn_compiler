# Research: sources/meson/test cases/frameworks/12 multiple gir/test.json

## Purpose
Defines harness expectations for `12 multiple gir` in a framework dependency integration test.

## Important APIs/Data Structures
Top-level JSON key(s): `expect_skip_on_jobname`, `installed`, `stdout`. Output matchers or harness fields: `stdout`, `installed`, `skip_on_jobname`.

## Control Flow
The Meson test harness reads this metadata after configure/build execution and compares recorded fields against the case outcome. The most visible expectation is:  * 0.61.0: {'"gnome.generate_gir" keyword argument "install_dir_gir" value "False"'}.

## Dependencies
Depends on Meson's test-case driver, JSON parsing, and the companion files in the same test-case directory.

## Integration Points
Integrated by Meson's test runner for the `12 multiple gir` case and paired with the adjacent build/source files.

## Risks
Expected-output lines are tightly coupled to diagnostics; wording, path formatting, or line-number changes in Meson can require fixture updates.

## Test/Build Signals
A useful signal is that the harness consumes this file without schema errors and the configured stdout/stderr or install checks match the expected result.
