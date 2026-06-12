# Research: sources/uclibc-ng/libpthread/nptl/allocatestack.c

## Purpose
Implements core NPTL stack and thread descriptor allocation plus stack cache, guard handling, fork reclamation, setxid coordination, static TLS initialization, and global-scope wait support.

## Important APIs/Data Structures
Important data/functions include `stack_cache`, `stack_used`, `__stack_user`, `get_cached_stack`, `__free_stacks`, `allocate_stack`, `__deallocate_stack`, `__reclaim_stacks`, `__nptl_setxid`, `__pthread_init_static_tls`, and `__wait_lookup_done`.

## Control Flow
Thread creation chooses user-provided or mmap-backed stacks, aligns TLS/TCB placement, allocates DTV/TLS, installs guards, initializes descriptor/robust state, and returns stack parameters. Deallocation caches or frees stacks; fork, setxid, static TLS, and global-scope helpers iterate protected stack lists.

## Dependencies
Depends on TLS loader helpers, low-level locks/futexes, list primitives, mmap/mprotect/munmap, `descr.h`, stack-growth macros, and kernel feature macros.

## Integration Points
Integrated directly with `pthread_create`, thread exit, fork handling, dynamic TLS after dlopen, credential-changing syscalls, and dynamic linker synchronization.

## Risks
Race-sensitive list and futex code can reuse live stacks, leak TLS, lose guard pages, corrupt interrupted fork state, or deadlock setxid. Architecture TLS and stack macros must match the ABI.

## Test/Build Signals
Test heavy create/join, custom stacks, guard-size failures, fork in multithreaded programs, dlopen TLS, executable-stack changes, and setuid/setgid coordination.
