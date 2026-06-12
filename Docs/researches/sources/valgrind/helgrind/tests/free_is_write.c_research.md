# Research: sources/valgrind/helgrind/tests/free_is_write.c

## Purpose
This test verifies Helgrind treats `free()` as a memory write-like event that can race with another thread's access to the same heap block.

## Important APIs/Data Structures
Global `s_mem` points to a ten-byte allocation. `thread_func()` sleeps and frees it. `main()` allocates, starts the freeing thread, then reads `s_mem[5]` without synchronization.

## Control Flow
The parent allocates memory and immediately creates a child. The child delays one second before `free(s_mem)`. The parent reads from the allocation in the meantime and then joins the child.

## Dependencies
The file depends on pthreads, malloc/free, sleep, assertions, and stdio. Its expected output is filtered by `filter_fiw` because arena-size text differs by platform.

## Integration Points
It exercises Helgrind's malloc/free replacement and race reporting for deallocation. It also integrates with stderr filtering for allocator diagnostics.

## Risks
The race relies on sleep timing to order the read near the free; scheduler changes can affect exact history but should still expose the intended conflict. The code uses a read despite the comment saying write, so report wording should be checked against actual access classification.

## Test/Build Signals
Expected Helgrind output reports a race/conflict involving memory deallocation and the client access; filtered output hides irrelevant arena-size differences.
