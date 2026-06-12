# Research: sources/valgrind/coregrind/m_syswrap/syswrap-amd64-darwin.c

## Purpose
This file provides AMD64 Darwin-specific thread-state conversion and thread hijacking support for Valgrind. Unlike many `syswrap-*` files, this one does not define a syscall table; it focuses on translating between Mach thread states and VEX guest state, starting Valgrind-managed threads on alternate stacks, and intercepting pthread/workqueue thread entry.

## Important APIs/Data Structures
Important functions include `thread_state_from_vex`, `thread_state_to_vex`, `build_thread`, `hijack_thread_state`, `pthread_hijack`, and `wqthread_hijack`. Static helpers convert `x86_thread_state64_t` and `x86_float_state64_t` to and from `VexGuestAMD64State`. The assembly entry points `_call_on_new_stack_0_1`, `_pthread_hijack_asm`, and `_wqthread_hijack_asm` are ABI shims. Key data structures are Mach `thread_state_t` flavors, `x86_THREAD_STATE64`, `x86_FLOAT_STATE64`, `ThreadState`, and Darwin `os_state` fields such as `pthread`, `lwpid`, `child_go`, and `child_done`.

## Control Flow
Mach-to-VEX conversion initializes or fills guest registers from thread-state structures. `hijack_thread_state` rewrites a Mach thread state so the real kernel thread starts in `start_thread_NORETURN` on a Valgrind stack. `pthread_hijack` waits for parent permission, blocks signals, initializes guest register state for `pthread_starter`, records stack and Mach port mappings, signals completion, then switches to the Valgrind scheduler stack. `wqthread_hijack` acquires the big lock, determines whether a workqueue thread is reused, initializes or reuses a `ThreadState`, maps kernel-allocated stacks when needed, and either continues an existing Valgrind thread or starts a new one.

## Dependencies
The file depends on Darwin configuration (`DARWIN_VERS`), Mach headers, VEX AMD64 state APIs, Valgrind scheduler, signal, address-space, debuginfo, translation-cache, malloc, and Darwin syscall wrapper internals. It relies on external Darwin helpers such as `allocstack`, `find_stack_segment`, `record_named_port`, `pthread_starter`, `wqthread_starter`, `start_thread_NORETURN`, and `ML_(notify_core_and_tool_of_mmap)`.

## Integration Points
This file connects Darwin kernel-created or pthread-created threads to Valgrind's `ThreadState` scheduler model. It informs core and tools about new mappings for stacks, pthread structures, and guard pages. It also feeds Mach thread APIs by converting VEX guest state into kernel-visible thread state flavors.

## Risks
Several comments mark incomplete state handling: segment registers, exception state, full FP/YMM state, and `build_thread` ending in `I_die_here`. Workqueue handling has version-specific `magic_delta` constants and lock-order comments that indicate subtle concurrency risk. Incorrect stack mapping or Mach port recording would affect scheduler correctness and tool memory maps.

## Test/Build Signals
Build signals include successful compilation for supported `DARWIN_VERS` branches and Mach type availability. Runtime signals should include pthread creation, workqueue reuse and non-reuse paths, correct stack mapping notifications, signal mask blocking on new threads, and register initialization checks for `pthread_starter` and `wqthread_starter`.
