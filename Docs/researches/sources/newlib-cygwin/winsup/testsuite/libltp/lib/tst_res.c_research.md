# Research: sources/newlib-cygwin/winsup/testsuite/libltp/lib/tst_res.c

## Purpose
This is the central LTP result-reporting implementation. It prints standardized PASS/FAIL/BROK/WARN/INFO lines, supports condensed output modes, tracks exit status bits, implements break helpers, and defines the shared `TESTDIR` variable used by temporary-directory helpers.

## Important APIs and Data Structures
- Public functions include `tst_res`, `tst_resm`, `tst_brk`, `tst_brkm`, `tst_brkloop`, `tst_brkloopm`, `tst_flush`, `tst_exit`, and `tst_environ`.
- Global counters exported to tests include `Tst_count`, `Tst_lptotal`, `Tst_lpstart`, `Tst_range`, `Tst_nobuf`, and `TESTDIR`.
- Required test globals are `TCID` and `TST_TOTAL`.
- Internal state includes `T_out`, `T_exitval`, `T_mode`, condensed-result buffers, and `Warn_mesg`.
- Output modes are `VERBOSE`, `CONDENSE`, `NOPASS`, and `DISCARD`, selected from the `TOUTPUT` environment variable.

## Control Flow
All reporting wrappers expand varargs into a message and ultimately call `tst_res` or `tst_print`. `tst_res` updates the exit bitmask, initializes output, checks `TOUTPUT` once, handles ranges, and either prints immediately or buffers for condensed output. `tst_condense` suppresses repeated identical results until a change or flush. `tst_brk` and `tst_brkloop` validate break types, report the current case, mark remaining cases as broken/configuration/retired, then optionally call cleanup. `tst_exit` flushes pending output and exits with non-result bits masked out.

## Dependencies
- `<errno.h>`, `<stdarg.h>`, and `test.h`.
- Uses libc I/O, memory allocation, `access`, `dup`, `fdopen`, `exit`, and file reads.
- Depends on result-type macros and environment names from `test.h`.

## Integration Points
Every LTP-style test in this area relies on this module for visible test output and final process status. `tst_tmpdir.c` shares `TESTDIR` through this file. Signal and setup helpers call `tst_brkm`, `tst_resm`, and `tst_exit` to preserve uniform harness semantics.

## Risks
- Varargs expansion uses `vsprintf` into fixed-size buffers, which is overflow-prone.
- Static/global state makes the module non-reentrant and unsuitable for concurrent independent test contexts.
- Condensed buffers allocate memory but are not always freed on flush.
- `cat_file` can recursively call `tst_print` while handling file I/O errors, which needs care to avoid confusing output state.

## Test/Build Signals
- A `UNIT_TEST` interactive main can exercise result types, ranges, break behavior, flushing, and file attachment.
- Runtime output shape and exit code are the main signals. `TOUTPUT=CONDENSE`, `NOPASS`, or `DISCARD` changes expected output.
