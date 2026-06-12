# Research: sources/pahole/tests/test_lib.sh

## Purpose
`test_lib.sh` provides common shell helpers for the pahole test scripts. It centralizes colored logging, vmlinux discovery, temporary file creation, pass/fail/skip exits, soft-failure accounting, and cleanup.

## Important APIs/Data Structures
Functions exported by sourcing include `check_color_support`, `color_print`, `get_vmlinux`, `make_tmpdir`, `make_tmpobj`, `make_tmpsrc`, `make_tmpfile`, `info_log`, `title_log`, `verbose_log`, `error_log`, `test_softfail`, `test_fail`, `check_softfail`, `test_pass`, `test_skip`, and `cleanup`. State variables include `color_support`, ANSI color variables, `outdir`, and `softfail_count`.

## Control Flow
Tests source this file, create `outdir` through `make_tmpdir`, install `trap cleanup EXIT`, run assertions, then call `test_pass`, `test_fail`, or `test_skip`. `get_vmlinux()` accepts an explicit path, falls back to `$vmlinux`, then calls `pahole --running_kernel_vmlinux` when absent.

## Dependencies
The helpers require POSIX shell features plus some Bash-style constructs in `verbose_log` callers and in the color check for `$BASH_VERSION`. They depend on `mktemp`, `tput`, `rm`, `rmdir`, and `pahole` for vmlinux autodiscovery.

## Integration Points
All listed pahole shell tests source this file. Exit code `2` is used for skips and missing vmlinux conditions. Logging helpers make test output consistent across BTF, flexible-array, perf prettify, and reproducible-build tests.

## Risks
`cleanup()` runs `rm ${outdir}/*` without quoting and may emit errors for empty directories or paths containing unusual characters. `color_print()` checks `$color_support` without ensuring it is initialized unless callers first call `check_color_support`. Some test scripts are `#!/bin/bash` while this file declares `#!/bin/sh`, so helper code should avoid drifting further into Bash-only syntax.

## Test/Build Signals
There is no standalone test target. Indirect signals are successful pass/fail/skip behavior in every shell test that sources it.
