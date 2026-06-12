# Research: sources/valgrind/exp-bbv/tests/amd64-linux/million.S

## Purpose
This minimal amd64 assembly test creates an approximately one-million-instruction workload for exp-bbv interval counting.

## Important APIs/data structures
The file defines `_start`, `test_loop`, and `exit`. It uses `%rcx` as the loop counter and `%rax`/`%rdi` for syscall setup.

## Control flow
The program executes two padding `xor` instructions, loads `%rcx` with 499997, loops with `dec` and `jnz`, then exits with Linux syscall 60. The comments document the intended total as `2 + 1 + 499997*2 + 3`.

## Dependencies
It depends on amd64 Linux syscall conventions and freestanding assembly build rules. No libc or startup code is used.

## Integration points
This is a baseline exp-bbv test for simple deterministic instruction counting and interval output. It is listed in the amd64-linux test `Makefile.am` and paired with `.vgtest`, `.stderr.exp`, and `.post.exp` files.

## Risks
The expected count assumes exact instruction emission and no assembler relaxation that changes the loop structure. Changes to Valgrind instruction counting or BBV interval handling can alter expected output.

## Test/build signals
The executable should exit zero. Under exp-bbv, the summary and postprocessed BBV output should match the one-million-instruction expectations.
