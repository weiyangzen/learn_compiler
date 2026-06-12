# Research: sources/ninja/src/clparser_test.cc

## Purpose

`clparser_test.cc` provides focused unit tests for `CLParser` line filters and whole-output parsing.

## Important APIs and Data Structures

- Tests call `CLParser::FilterShowIncludes()`, `CLParser::FilterInputFilename()`, and `CLParser::Parse()`.
- Each parse test inspects `filtered_output`, `err`, and `parser.includes_`.
- Platform-conditional expected input checks Windows and non-Windows normalization of duplicate include paths.

## Control Flow

The tests first validate raw prefix extraction and source filename filtering. Subsequent tests parse small output transcripts, verify that non-include compiler text is preserved, include lines are removed from output, system headers are filtered, duplicate headers are deduplicated, and filename echo suppression stops after `/showIncludes` output has started.

## Dependencies

The file includes `clparser.h`, `test.h`, and `util.h`. It depends on the test framework macros and platform-specific behavior compiled into `CLParser::Parse()`.

## Integration Points

These tests pin the behavior expected by MSVC build integration and the deps-log path that consumes `includes_`. They also protect the user-facing compiler-output filtering behavior.

## Risks

The cases are intentionally small and do not stress very large output, localized prefixes beyond one custom prefix example, or all Windows path normalization edge cases. The system-header heuristic is tested only by representative substrings.

## Test and Build Signals

Passing this file signals stable `/showIncludes` parsing, filtered output, duplicate handling, and basic platform normalization. `clparser_perftest.cc` should be used for performance-sensitive parser changes.
