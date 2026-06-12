# Research: sources/meson/unittests/taptests.py

## Purpose
This Meson unittest module verifies `mesonbuild.mtest.TAPParser` behavior against TAP input streams. It is focused on parser event sequencing: plans, tests, version lines, bailout records, unknown lines, YAML blocks, diagnostics, and parser error recovery.

## Important APIs/Data Structures
- Test class: `TAPParserTests`.
- Helper assertions: `assert_test`, `assert_plan`, `assert_version`, `assert_error`, `assert_unexpected`, `assert_bailout`, `assert_last`, `parse_tap`, `parse_tap_v13`.
- Test methods covered: 35 methods including `test_empty`, `test_empty_plan`, `test_plan_directive`, `test_one_test_ok`, `test_one_test_with_number`, `test_one_test_with_name`, `test_one_test_not_ok`, `test_one_test_todo`, `test_one_test_skip`, `test_one_test_skip_failure`, `test_many_early_plan`, `test_many_late_plan` and more.
- External data structures under test: `TAPParser.Test`, `TAPParser.Plan`, `TAPParser.Version`, `TAPParser.Error`, `TAPParser.UnknownLine`, `TAPParser.Bailout`, and `TestResult` enum values such as `OK`, `FAIL`, `SKIP`, `EXPECTEDFAIL`, and `UNEXPECTEDPASS`.

## Control Flow
Each test constructs a TAP string, wraps it in `io.StringIO`, calls `TAPParser().parse(...)`, and then advances the returned iterator event by event. The assertion helpers compare exact event dataclass values, while `assert_last` enforces that no extra parser events remain. The file deliberately tests both early and late plans, duplicate or mismatched plans, implicit numbering, directive parsing, bailout termination, and TAP v13 YAML block handling.

## Dependencies
The module imports only `unittest`, `io`, and Meson test parser types from `mesonbuild.mtest`. It does not touch the filesystem or invoke a build backend, so it is a fast parser-level unit test.

## Integration Points
The tests protect Meson's TAP-consuming test runner. Any change to `TAPParser.parse()` or `TestResult` mapping must preserve the event stream expected here because higher-level `meson test` result reporting consumes the same parser outputs.

## Risks
The main risk is parser compatibility drift: TAP output from external test tools can be malformed, partially numbered, or include directives/YAML. If these tests are weakened, Meson could misclassify skips, TODOs, unexpected passes, plan mismatches, or bailout behavior. Another risk is event ordering; callers rely on errors being yielded at specific points instead of only raised globally.

## Test/Build Signals
Run signal: execute the unittest target that includes `TAPParserTests` with Python, or run Meson's unit test suite. Passing requires exact iterator events and StopIteration checks for all TAP cases in this file.
