# Research: sources/valgrind/auxprogs/ltp-error-patterns.txt

## Purpose
`ltp-error-patterns.txt` is a grep pattern list used by `ltp-tester.sh` to flag Valgrind or tool-level failures in LTP logs.

## Important APIs/Data Structures
- Each line is a basic grep pattern consumed through `grep -f`.
- Patterns include internal Valgrind failure markers such as `VALGRIND INTERNAL ERROR`, `^valgrind:`, `WARNING: unhandled`, `unhandled`, `Valgrind does not support`, and `Valgrind abort`.

## Control Flow
The file has no executable control flow. During each LTP testcase, `ltp-tester.sh` runs `grep -f ltp-error-patterns.txt log*` inside the testcase log directory and treats any match as a failure.

## Dependencies
It depends on GNU/POSIX `grep` pattern-file behavior and the exact log filenames produced by `ltp-tester.sh`. Pattern semantics are regular-expression based, not fixed-string based.

## Integration Points
This file is part of the LTP Valgrind validation pipeline. It augments output diffs by catching internal Valgrind messages even when native and Valgrind stderr streams otherwise look similar.

## Risks
- Broad patterns such as `unhandled` can produce false positives if LTP emits that word for expected reasons.
- Missing new Valgrind diagnostic phrases can allow real failures through.
- Regex metacharacters are interpreted by `grep`, so edits should account for pattern syntax.

## Test/Build Signals
Signals are produced by `ltp-tester.sh`: matching lines are written to `error-patterns-found.txt`, appended to `$LOGDIR/$exe.log`, and convert the testcase `.trs` result to `FAIL`. Pattern changes can be tested with representative log snippets and `grep -f`.
