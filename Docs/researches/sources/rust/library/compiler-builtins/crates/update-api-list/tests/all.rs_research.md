# Research: sources/rust/library/compiler-builtins/crates/update-api-list/tests/all.rs

## Purpose

This test implements tidy-style checks for sorted blocks and exhaustive public API blocks in tracked compiler-builtins files.

## Important APIs/Data Structures

`PUBLIC_FUNCTIONS` reads `etc/function-list.txt`. Helpers include `tidy_lists`, `validate_delimited_block`, `ensure_contains_api`, and `ensure_sorted`.

## Control Flow

`tidy_lists` runs `git ls-files`, skips directories and itself, reads each file, and scans for marker pairs. Blocks between `verify-sorted-start/end` are compared against sorted order. Blocks between `verify-apilist-start/end` must mention every function from the public function list using a boundary-aware regex.

## Dependencies

Dependencies are git, filesystem access, `pretty_assertions::assert_str_eq`, `regex`, and `update_api_list::WORKSPACE_ROOT`.

## Integration Points

It integrates with benchmark and generated lists, including marker blocks in selected libm-test benchmark files.

## Risks

The test assumes execution inside a git checkout and may fail outside one. Regex matching by name can be fooled by comments or generated identifiers but is suitable for tidy coverage.

## Test/Build Signals

Signal is a passing `tidy_lists` test. Failures identify the relative path and marker start line.
