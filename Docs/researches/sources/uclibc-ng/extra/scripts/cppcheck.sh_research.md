# Research: sources/uclibc-ng/extra/scripts/cppcheck.sh

## Purpose
This wrapper lets the uClibc build run the real compiler while also invoking `cppcheck` on compiled source files with matching include and optional define arguments.

## Important APIs/Data Structures
Environment inputs are `REAL_CC`, `CPPCHECK_FLAGS`, `and CPPCHECK_LIMIT. The script parses compiler command-line arguments`, `collecting source/include arguments into args and optionally -D/-U values into limits`.

## Control Flow
It first executes `${REAL_CC} $@`; if that succeeds, it scans the arguments. Non-compile or introspection invocations exit early. If a source argument is found, it execs `cppcheck` with collected flags.

## Dependencies
It depends on POSIX shell, a real C compiler, and `cppcheck` in `PATH` when checks are enabled.

## Integration Points
The intended integration is `make REAL_CC=gcc CC=extra/scripts/cppcheck.sh`, allowing static analysis alongside the normal build command stream.

## Risks
Argument parsing is simple shell word iteration and may mishandle spaces or unusual compiler flags. The script has an apparent `limit`/`limits` variable typo in the `-D|-U` separated-argument branch, which can drop or mis-handle limiting options.

## Test/Build Signals
Successful compile-only invocations should run the real compiler and then `cppcheck`. Non-source commands such as `-dump*` or `--print*` should exit without static analysis.
