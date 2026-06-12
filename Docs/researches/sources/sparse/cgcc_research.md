# Research: sources/sparse/cgcc

## Purpose
This Perl wrapper runs sparse checking alongside the real C compiler, translating compiler options into sparse target specs and forwarding appropriate options.

## Important APIs/data structures
Important variables include `$cc`, `$check`, `$ccom`, `$do_check`, `$do_compile`, `$gendeps`, `$m32`, `$m64`, `$gcc_base_dir`, and `$multiarch_dir`. Key subroutines are `check_only_option`, `quote_arg`, `float_types`, and `add_specs`.

## Control flow
The script parses command-line arguments, decides whether any C source or stdin needs checking, handles special options such as `-no-compile`, `-x`, dependency generation, `-target=`, GCC base, and multiarch directory. It runs sparse first when checking is enabled, then execs the compiler if compilation remains enabled.

## Dependencies
It depends on Perl, a real C compiler from `REAL_CC` or `cc`, the sparse binary from `CHECK` or `sparse`, `uname`, and compiler queries such as `-dumpmachine`, `-print-file-name=`, and `-print-multiarch`.

## Integration points
The Makefile installs `cgcc` and uses it for `selfcheck` with `CHECK=./sparse ./cgcc -no-compile`. It bridges normal compiler invocations to sparse diagnostics.

## Risks
Argument quoting is custom and may miss unusual shell metacharacters. Host spec inference is heuristic. Dependency-generation mode disables checking so make dependency runs do not produce sparse diagnostics.

## Test/build signals
Signals include `make selfcheck`, verbose `-v` output showing sparse/compiler commands, and correct behavior with `-no-compile`, `-x c`, target specs, and check-only warning flags.
