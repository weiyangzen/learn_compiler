# Research: sources/valgrind/none/tests/amd64/smc1.c

## Purpose
This test validates Valgrind's handling of self-modifying code on amd64. It rewrites already translated executable memory so that repeated calls alternate between two target functions.

## Important APIs/Data Structures
`code` is an executable heap mapping. `set_dest(Addr dest)` writes machine code for `movabsq $dest,%rax; pushq %rax; ret` into `code[0..11]`. Functions `p()` and `q()` are the two call targets. The `aa`/`bb`/`cc`/`dd` noinline chain forces an indirect call through `code`.

## Control Flow
`main()` maps writable/executable memory, then five times writes a trampoline to `p`, calls through the indirection chain, rewrites the same code bytes to target `q`, and calls again. It finally unmaps the code buffer.

## Dependencies
The file uses `<stdio.h>`, `<assert.h>`, `tests/sys_mman.h`, executable `mmap`, and amd64 instruction encoding emitted byte by byte.

## Integration Points
The amd64 makefile distributes `smc1.stderr.exp`, `smc1.stdout.exp`, and `smc1.vgtest`, and builds `smc1` as a check program.

## Risks
The test requires a platform policy permitting writable executable mappings. The exact trampoline byte sequence is amd64-specific. If Valgrind incorrectly keeps stale translations, output repeats `p` instead of alternating.

## Test/Build Signals
Correct stdout alternates `in p 0`, `in q 1`, continuing through `in q 9`. A stale-code regression prints only `p` calls after the first translation.
