# Research: sources/valgrind/exp-bbv/tests/amd64-linux/complex_rep.S

## Purpose
This amd64 assembly test stresses exp-bbv's handling of back-to-back and looped `rep stosb` instructions. It targets corner cases where repeated string instructions should count as single retired instructions rather than one instruction per byte.

## Important APIs/data structures
The executable defines `_start`, `rep_loop`, and `exit`, plus a 16 KiB `buffer1` in BSS. It uses `cld`, register setup for `%rcx` and `%rdi`, and repeated `rep stosb` instructions.

## Control flow
The test first runs a 1024-count `rep stosb`, immediately follows it with two zero-count `rep stosb` instructions, then explicitly tests a zero-count `rep stosb`. It then loops 1024 times, running two 1024-count `rep stosb` operations per iteration, before exiting through the Linux `exit` syscall.

## Dependencies
It depends on amd64 Linux syscall conventions and x86 string-instruction semantics. It is built freestanding and linked without libc.

## Integration points
This program is paired with exp-bbv expected output to verify `per_instruction_BBV_rep()` and `close_out_reps()` behavior for repeated and adjacent `rep` instructions.

## Risks
The expected instruction count is tightly tied to assembler output and Valgrind's translation of `rep` string operations. Any change in exp-bbv's prefix decoder or Valgrind's handling of zero-count `rep` operations can alter the result.

## Test/build signals
The important signal is the exp-bbv total/rep summary, expected to align with the comment's hardware-counter-derived count. Runtime exit status should be zero with no stdout unless instrumentation or syscall handling fails.
