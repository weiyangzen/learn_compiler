# Research: sources/newlib-cygwin/winsup/cygwin/create_posix_thread.cc

## Purpose

`create_posix_thread.cc` replaces direct `CreateThread` usage for POSIX threads so Cygwin controls stack placement, guard pages, thread-local storage setup, and cleanup. It also provides the main-thread stack relocation helper used during Cygwin startup.

## Important APIs/Data Structures

- `struct pthread_wrapper_arg` carries the user start routine, argument, stack allocation bounds, stack limit, and guard size.
- `pthread_wrapper(PVOID arg)` switches from the temporary OS stack to the Cygwin-managed stack and then calls the user thread routine.
- `class thread_allocator` reserves stack address ranges, using either `VirtualAlloc2` with address requirements or an older round-robin allocator.
- Global allocator: `thread_allocator thr_alloc`.
- `create_new_main_thread_stack(PVOID &allocationbase)` creates a controlled main-thread stack.
- `create_posix_thread(...)` creates a pthread-compatible Windows thread with Cygwin stack ownership.

## Control Flow

`create_posix_thread` allocates a wrapper argument from cygheap. If the caller provided a stack, it records that range and disables automatic deallocation. Otherwise it rounds stack and guard sizes, reserves address space through `thr_alloc`, commits guard and initial stack pages, and records bounds for the wrapper.

It creates a small temporary OS thread stack with `CreateThread(..., STACK_SIZE_PARAM_IS_A_RESERVATION)`. The thread starts in `pthread_wrapper`, marks the process threaded, copies and frees the wrapper argument, patches the TEB stack base/limit/deallocation fields, optionally updates the thread stack guarantee, initializes `_cygtls`, then architecture-specific assembly switches the stack pointer to the Cygwin stack, releases the temporary OS stack, and calls the real thread function.

`create_new_main_thread_stack` reads executable stack reserve/commit sizes, allocates a stack in the pthread stack area, commits guard and initial pages, patches the current TEB stack bounds, and returns the new stack pointer used by startup assembly.

`thread_allocator` prefers `VirtualAlloc2` constrained to the thread storage range and falls back to mmap storage for very large stacks. On older systems it scans down the reserved thread range and skips occupied regions via `VirtualQuery`.

## Dependencies

- Cygwin memory boundaries from `create_posix_thread.h` and `mmap_alloc.h`.
- cygheap allocation helpers `ccalloc` and `cfree`.
- Windows APIs: `CreateThread`, `VirtualAlloc`, `VirtualAlloc2`, `VirtualFree`, `VirtualQuery`, `SetThreadStackGuarantee`, `GetModuleHandle`, and TEB access.
- Runtime state: `wincap`, `__isthreaded`, `_my_tls`, and `__CYGTLS_PADSIZE__`.
- PE headers are read to get stack reserve/commit values.

## Integration Points

- Used by pthread creation paths and by `dcrt0.cc` startup stack relocation.
- Initializes `_cygtls` before entering the user thread function.
- Supplies thread stacks in predictable address regions so fork and TLS computations can reproduce stack state.
- Cooperates with `wincap` to select modern or legacy memory allocation APIs.

## Risks

- Architecture-specific assembly must preserve ABI details and stack alignment.
- Incorrect TEB stack fields or deallocation ownership can leak stacks or let Windows free application-provided memory.
- Guard-size and commit-size calculations must leave the dead zone uncommitted.
- `thr_alloc` has no explicit external lock in this file; concurrent stack allocation depends on the surrounding allocator/API behavior.
- Failure after wrapper allocation but before thread creation can leave wrapper memory allocated when stack allocation fails early.

## Test/Build Signals

- Build must select either the x86_64 or AArch64 assembly branch; other targets intentionally fail.
- Thread tests should verify pthread creation with default stacks, explicit user stacks, large stacks, and custom guard sizes.
- Startup tests should verify main-thread stack relocation and fork child stack restoration.
- Runtime checks should include stack overflow guard behavior and absence of leaks after failed thread creation.
