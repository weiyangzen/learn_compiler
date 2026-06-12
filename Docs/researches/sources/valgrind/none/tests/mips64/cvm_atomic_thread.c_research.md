# Research: sources/valgrind/none/tests/mips64/cvm_atomic_thread.c

## Purpose
This file stress-tests Cavium OCTEON2 atomic memory operations across two processes sharing memory. It is based on Valgrind's atomic increment tests and validates that atomic updates remain coherent when parent and child repeatedly update shared pages.

## Important APIs/Data Structures
`N` is 19 and `NNN` is 3456987 repetitions. `p1_expd` and `p2_expd` hold expected final 32-bit and 64-bit values for each test slot. `IS_8_ALIGNED` checks page offsets. The `atomic_*` noinline wrappers execute individual OCTEON2 operations: `saa`, `saad`, `laa`, `laad`, `law`, `lawd`, `lai`, `laid`, `lad`, `ladd`, `lac`, `lacd`, `las`, and `lasd`. Helper macros `TRIOP_AND_SAA`, `TRIOP_AND_SAAD`, `BINOP_AND_SAA`, and `BINOP_AND_SAAD` combine load-atomic operations with store-atomic accumulation into another shared location.

## Control Flow
When `_MIPS_ARCH_OCTEON2` is defined, `main()` maps 19 shared anonymous pages, creates one 32-bit slot and one 64-bit slot in each page, zeros them, then forks. Parent and child execute the same long loop of atomic operations over all slots. The parent waits for the child, prints the final slot values, compares each pair against the expected arrays, prints `PASS` or `FAIL`, and exits. The child returns status 1; the parent only asserts that it exited normally.

## Dependencies
The file depends on `<stdlib.h>`, `<stdio.h>`, `<string.h>`, `<assert.h>`, `<unistd.h>`, `<sys/wait.h>`, and `tests/sys_mman.h`. It requires shared anonymous `mmap`, `fork`, `waitpid`, MIPS64/OCTEON2 assembler support, and process-shared atomic behavior for the tested instructions.

## Integration Points
This is a high-value Valgrind integration test for guest atomic memory semantics, process-shared mappings, and OCTEON2 instruction translation. It complements single-process instruction sweeps by testing interprocess contention and final-state convergence.

## Risks
The repetition count is large, so the test can be slow under instrumentation. The expected values assume exactly two workers running the same loop and depend on 32-bit wraparound for `int` slots. Mapping setup assumes a page is at least 1024 bytes. If Valgrind changes scheduling, signal behavior, or atomicity modeling incorrectly, failures may appear as final-value mismatches rather than crashes.

## Test/Build Signals
Build success requires OCTEON2 instruction support and the Valgrind test `sys_mman` compatibility header. Runtime success prints all final summaries, `PASS 1` through `PASS 19`, and `parent exits`. I did not run it locally because it requires the target MIPS OCTEON2 environment and is intentionally long-running.
