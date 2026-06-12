# Research: sources/llvm-project/openmp/tools/archer/tests/deflake.bash

## Purpose

rerun flaky Archer race tests until a TSan report appears or a retry limit is reached.

## Important APIs and Data Structures

Bash loop control, `MAX_TRIES=10`, process execution via `$@`, and a grep for `ThreadSanitizer: reported` in captured output.

## Control Flow

The script repeatedly runs the requested command, prints each try, exits successfully once a TSan report is observed, and otherwise exits with the last command status after the retry budget.

## Dependencies

No external include/import dependency is declared directly in this file.

## Integration Points

Referenced by `%deflake` in `lit.cfg` for Archer race-test execution.

## Risks

Retries can hide nondeterminism but cannot fix a test that never emits the expected TSan report. The grep condition is tied to TSan wording.

## Test and Build Signals

Build signal is successful compilation of this source in its parent test/build context. The surrounding Archer suite generally depends on TSan-capable builds.
