# Research: sources/valgrind/none/tests/s390x/filter_stderr

## Purpose
`filter_stderr` is a tiny stderr normalizer used by generated emulation-warning tests.

## Important APIs/Data Structures
It is a sed script, not a C API. It deletes Valgrind warning explanation lines matching `^[*][*]    at 0x........: .*`.

## Control Flow
The script reads stdin and applies one deletion expression. Nonmatching lines pass through unchanged.

## Dependencies
It depends on `sed` and POSIX-style regular expression behavior. `emwarn-gen.pl` pipes Valgrind output through it.

## Integration Points
This script keeps emulation-warning output stable by removing address-bearing stack/context lines before comparison or display.

## Risks
If Valgrind warning formatting changes, this filter may fail to remove volatile addresses or may remove too much if another line matches the pattern.

## Test/Build Signals
There is no build step. The signal is cleaner generated warning output from `emwarn-gen.pl`.
