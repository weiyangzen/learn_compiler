# Research: sources/valgrind/exp-bbv/tests/filter_bb

## Purpose
Shell filter for exp-bbv output that removes nondeterministic basic-block identifiers while preserving aggregate counts.

## Important APIs/Data Structures
The script derives `dir` from `dirname $0`, invokes the shared Valgrind `filter_stderr_basic`, then runs a `sed` substitution that replaces `:<digits>*:` style block-number fields with a space.

## Control Flow
Input is streamed through `filter_stderr_basic` first. The resulting stream is passed to `sed`, which normalizes basic-block IDs in one pass and writes to stdout.

## Dependencies
Depends on POSIX shell, `dirname`, `sed`, and `../../tests/filter_stderr_basic` relative to the exp-bbv tests directory.

## Integration Points
Used by exp-bbv `.vgtest` post-processing where multithreaded benchmarks can assign basic-block numbers nondeterministically but still need deterministic total counts.

## Risks
The regular expression is intentionally narrow. If exp-bbv changes the block-id syntax, the filter may leave nondeterministic numbers in output or accidentally remove meaningful colon-delimited data.

## Test/Build Signals
Passing behavior is deterministic filtered output that keeps total counts while hiding per-block numeric identities. Failures appear as expected-output diffs containing changing block IDs.
