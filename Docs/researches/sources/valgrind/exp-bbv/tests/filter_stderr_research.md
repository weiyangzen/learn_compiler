# Research: sources/valgrind/exp-bbv/tests/filter_stderr

## Purpose
Top-level exp-bbv stderr filter that keeps only Valgrind/comment-style lines beginning with `#` and removes blanks.

## Important APIs/Data Structures
The script is a POSIX shell pipeline. It locates the shared `filter_stderr_basic`, then applies two `sed` filters: delete lines not starting with `#`, and delete empty lines.

## Control Flow
All input passes through Valgrind's common stderr normalization first. Non-`#` lines are dropped, then empty lines are dropped, producing compact deterministic stderr for expected-file comparison.

## Dependencies
Depends on POSIX shell, `dirname`, `sed`, and `../../tests/filter_stderr_basic`.

## Integration Points
Architecture-specific exp-bbv filters delegate to this file, so changes affect ARM, PPC, x86, and other exp-bbv stderr expectations.

## Risks
The filter intentionally discards non-comment diagnostics. That is useful for stable tests but can hide new user-facing warnings unless expected outputs or harnesses check them elsewhere.

## Test/Build Signals
Passing signal is stable stderr with only non-empty `#` lines after common Valgrind filtering.
