# Research: sources/valgrind/memcheck/tests/threadname.c

## Purpose

`threadname.c` verifies Memcheck reporting in a nested pthread scenario where threads set names and then trigger invalid writes. It helps ensure diagnostics can include or survive thread-name metadata across parent and child thread creation.

## Important APIs/Data Structures

- `children[3]` stores pthread identifiers for nested thread creation.
- `bad_things(int offset)` allocates `offset` bytes, writes one byte past the allocation at `m[offset]`, and frees the block.
- `child_fn_0`, `child_fn_1`, and `child_fn_2` form nested pthread entry points.
- `child_fn_1` and `child_fn_2` call `pthread_setname_np`; the Darwin signature is handled separately.
- `VALGRIND_PRINTF()` emits a message from inside `child_fn_1`.

## Control Flow

`main()` first triggers an off-by-one heap write with offset 1, then creates `child_fn_0` and joins it. `child_fn_0` triggers offset 2, creates and joins `child_fn_1`. `child_fn_1` names itself `"try1"`, triggers offset 3, prints through Valgrind, then creates and joins `child_fn_2`. `child_fn_2` sets a 15-character name and triggers offset 4. After the child chain completes, `main()` triggers offset 5 and exits.

## Dependencies

The file includes `config.h`, pthreads, string/allocation APIs, optional `<sys/prctl.h>`, process types, unistd, assertions, and `valgrind.h`. It depends on platform-specific `pthread_setname_np` signatures and Valgrind client request support.

## Integration Points

This test integrates with Memcheck's error reporting for named threads, nested thread creation, and client-request printing. The fixed invalid-write offsets create multiple report sites across main and child threads for expected-output matching.

## Risks

`bad_things()` writes exactly one byte past each allocation, so allocator behavior must preserve detectable redzones. Thread name length and `pthread_setname_np` availability vary by platform; this file only switches the function signature for Darwin, relying on config/build logic for other cases. Nested scheduling can affect output ordering unless the harness filters it.

## Test/Build Signals

The program should compile and link with pthread support and Valgrind headers. Under Memcheck it should produce invalid-write diagnostics for each `bad_things()` call and include useful thread naming context where supported. The explicit `VALGRIND_PRINTF` line should appear in Valgrind-mediated output.
