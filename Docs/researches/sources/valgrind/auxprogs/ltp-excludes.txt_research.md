# Research: sources/valgrind/auxprogs/ltp-excludes.txt

## Purpose
`ltp-excludes.txt` lists Linux Test Project syscall tests that the Valgrind LTP runner should skip by default because they are too slow, timeout-prone, or exercise behavior Valgrind intentionally does not support.

## Important APIs/Data Structures
- Comment lines document categories of exclusions.
- Plain test names are consumed by `grep -v -f` in `ltp-tester.sh`.
- Excluded groups include slow tests, `fcntl` timeout cases, unsupported clone flag coverage, allocator mallinfo expectations, and long-running shared-memory control tests.

## Control Flow
The file has no execution logic. `ltp-tester.sh` builds its default file list with `find testcases/kernel/syscalls -executable -and -type f | sort | grep -v -f ltp-excludes.txt`.

## Dependencies
It depends on LTP syscall executable basenames and grep pattern matching. The patterns are not anchored in this file, so a line can exclude any path containing the listed text.

## Integration Points
This is a policy input for Valgrind's LTP test harness. It is bypassed when `TESTS` is set, because the tester then selects individual tests instead of applying the full-suite exclude list.

## Risks
- Unanchored grep patterns may exclude more than a single intended executable if names overlap.
- LTP testcase renames can make exclusions stale.
- Removing an exclusion can turn routine runs into very long or unsupported test sessions.

## Test/Build Signals
A useful signal is `ltp-tester.sh`'s selected test count and the absence of known slow or unsupported cases from the generated `files` list. Changes should be checked with the same `find | sort | grep -v -f` pipeline against the intended LTP version.
