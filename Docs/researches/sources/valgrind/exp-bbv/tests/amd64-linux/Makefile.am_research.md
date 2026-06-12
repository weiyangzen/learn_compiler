# Research: sources/valgrind/exp-bbv/tests/amd64-linux/Makefile.am

## Purpose
This Automake file builds the amd64-linux freestanding assembly tests for `exp-bbv`. The tests exercise instruction counting, `rep` prefix handling, `fldcw` detection, clone/thread output, and a larger Linux-logo-style workload.

## Important APIs/data structures
`check_PROGRAMS` lists `million`, `rep_prefix`, `fldcw_check`, `complex_rep`, and `clone_test`, with `ll` added when the compiler is not ICC. Each program maps to a `.S` source. `EXTRA_DIST` lists `.vgtest`, expected stderr/stdout/post files, and `filter_stderr`.

## Control flow
The file includes `Makefile.tool-tests.am`, declares distributed scripts and expected files, enables assembler flags with `-ffreestanding`, and links tests with `-nostartfiles -nodefaultlibs @LDFLAG_NO_PIE@`. If `COMPILER_IS_ICC` is false, it adds `-Xassembler -I$(top_srcdir)/exp-bbv/tests` so `ll.S` can include shared logo data.

## Dependencies
It depends on an assembler/linker capable of amd64 Linux syscall-level programs, Valgrind's test build rules, and expected-output files not listed as sources here. The `ll` test depends on compiler support for `-Xassembler`.

## Integration points
These programs are consumed by `.vgtest` descriptors in the same directory and run under the exp-bbv tool. `filter_stderr` delegates to the parent filter to normalize Valgrind/BBV summaries before comparison.

## Risks
The tests avoid libc and startup files, so portability depends on Linux syscall numbers and amd64 ABI details. PIE defaults are explicitly disabled through `@LDFLAG_NO_PIE@`; toolchain changes can break absolute-address assembly. Conditional omission of `ll` under ICC means expected coverage differs by compiler.

## Test/build signals
Successful `make check` builds all listed assembly programs and compares their exp-bbv outputs with `.stderr.exp`, `.stdout.exp`, and `.post.exp` files. Build failures usually come from assembler syntax, no-PIE linking, or missing include support for `ll.S`.
