# Research: sources/valgrind/auxprogs/posixtestsuite-1.5.1-diff-results

## Purpose
`posixtestsuite-1.5.1-diff-results` compares two POSIX test suite result files while ignoring lines that record the `GRIND=` runner setting.

## Important APIs/Data Structures
- The script expects exactly two result-file arguments.
- `usage()` prints a short invocation message.
- Temporary files `tmptmp_1` and `tmptmp_2` hold filtered results.
- `grep -v GRIND=` removes runner annotation lines before comparison.

## Control Flow
The script validates argument count, echoes the compared files, removes stale temporary files, filters each input into a temp file, and runs `diff -U2` over the filtered results.

## Dependencies
It depends on POSIX shell, `grep`, `diff`, and readable result files from the patched POSIX testsuite workflow.

## Integration Points
It pairs with `posixtestsuite-1.5.1-diff.txt`, whose patch adds `GRIND=` annotations and Valgrind execution support. This helper lets developers compare native and Valgrind result files without those expected annotation differences.

## Risks
- Temporary filenames are fixed in the current directory and can collide with user files.
- `grep -v GRIND=` removes any line containing that substring, not only the expected annotation lines.
- No cleanup is performed after the final diff.

## Test/Build Signals
A zero diff after filtering indicates equivalent result files modulo `GRIND=` lines. Useful checks are two identical files, files differing only by `GRIND=`, and files with a known real result difference.
