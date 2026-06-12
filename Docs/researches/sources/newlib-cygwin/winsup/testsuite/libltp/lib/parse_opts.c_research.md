# Research: sources/newlib-cygwin/winsup/testsuite/libltp/lib/parse_opts.c

## Purpose
This file implements the LTP/USC standard option parser and loop-control hooks used by syscall tests. It centralizes options for iteration counts, wall-clock duration, delays, concurrent copies, pause-before-start, timing, errno logging, and functional-test toggling.

## Important APIs and Data Structures
- `parse_opts(int ac, char **av, option_t *user_optarr, void (*uhf)())` parses standard and user short options and returns an error string or `NULL`.
- `STD_opts_help()` and `print_help()` emit standard and user help.
- `usc_global_setup_hook()` forks requested copies, handles `TEST_PAUSE`, and applies special setup hooks.
- `usc_test_looping(int counter)` implements `TEST_LOOPING`.
- Global state includes `STD_FUNCTIONAL_TEST`, `STD_TIMING_ON`, `STD_PAUSE`, `STD_INFINITE`, `STD_LOOP_COUNT`, `STD_COPIES`, `STD_ERRNO_LOG`, `STD_LOOP_DURATION`, `STD_LOOP_DELAY`, `TEST_RETURN`, `TEST_ERRNO`, `tblock`, and `STD_ERRNO_LIST`.
- `struct std_option_t` describes built-in options; `struct usc_bigstack_t` supports recursive stack-stress hooks.

## Control Flow
`parse_opts` builds a combined getopt string from built-in and caller-supplied short options, then loops through `getopt`. Standard switches update global test state; user switches set caller-provided flags or argument pointers. After command-line parsing, environment variables such as `USC_ITERATION_ENV`, `USC_NO_FUNC_CHECK`, `USC_LOOP_WALLTIME`, `USC_LOOP_DELAY`, and `USC_COPIES` fill in defaults unless overridden. Additional `USC_*` variables enable stress hooks for barriers, sbrk growth, shared memory placeholders, and recursive calls.

`usc_global_setup_hook` forks `STD_COPIES - 1` children, optionally pauses for `SIGUSR1`, records the starting break when sbrk hooks are active, and performs initial sbrk expansion. `usc_test_looping` lazily computes stop time and delay intervals, applies per-iteration delay and recursion/sbrk hooks, then returns whether another test iteration should run.

## Dependencies
- Standard C/POSIX headers for getopt, signals, time, fork, environment, and memory allocation.
- LTP headers `test.h` and `usctest.h`.
- Cygwin includes `<getopt.h>` explicitly under `__CYGWIN__`.
- Macros from `usctest.h` call `usc_global_setup_hook` and `usc_test_looping`.

## Integration Points
Tests call `parse_opts` near program start, `TEST_PAUSE` after setup, and wrap cases in `TEST_LOOPING(lc)`. The globals defined here back the `TEST(...)` macro family and standard result cleanup behavior across the libltp test suite.

## Risks
- The module is heavily global-state based and not reentrant.
- `get_current_time` returns `int` microseconds since epoch, which can overflow on modern systems.
- Several stress hook branches look legacy or incomplete; shared-memory variables are parsed but not visibly acted on here.
- The user option handling assumes `user_optarr` is valid when getopt returns a non-standard option.
- Some allocation paths are unchecked or only partially checked.

## Test/Build Signals
- A `UNIT_TEST` block exercises parsing, pausing, looping, and timing through a small main.
- Build depends on `usctest.h` definitions for `option_t`, `USC_*` environment names, timing structures, and macros.
