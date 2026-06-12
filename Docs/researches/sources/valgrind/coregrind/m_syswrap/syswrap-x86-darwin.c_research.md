# Research: sources/valgrind/coregrind/m_syswrap/syswrap-x86-darwin.c

## Purpose

`syswrap-x86-darwin.c` supplies the x86/Darwin-specific pieces of Valgrind's syscall and thread-wrapping layer. Its main responsibilities are converting between Mach i386 thread-state records and VEX x86 guest state, preparing real Darwin thread contexts so they enter Valgrind's scheduler, and hijacking Darwin pthread/workqueue thread starts so kernel-created user threads become tracked Valgrind `ThreadState` instances.

The file is compiled only under `VGP_x86_darwin`, so all register layouts, assembly symbols, Mach types, and Darwin-version branches are specifically for 32-bit x86 Darwin.

## Important APIs and Data Structures

- `thread_state_from_vex()` and `thread_state_to_vex()` convert between Mach `thread_state_t` buffers and `VexGuestArchState` for `i386_THREAD_STATE` and `i386_FLOAT_STATE`.
- `x86_thread_state32_from_vex()` and `x86_thread_state32_to_vex()` map scalar registers, segment registers, stack pointer, instruction pointer, and eflags between `i386_thread_state_t` and `VexGuestX86State`.
- `x86_float_state32_from_vex()` and `x86_float_state32_to_vex()` copy the XMM register block between `i386_float_state_t` and VEX guest state.
- `build_thread()` allocates and partially initializes a Valgrind `ThreadState` from a Mach thread state, but contains `I_die_here`, marking it as unfinished or unreachable in this implementation path.
- `hijack_thread_state()` edits a Mach i386 thread state so the real kernel thread starts at `start_thread_NORETURN` on a Valgrind-owned stack.
- `call_on_new_stack_0_1()` is an x86 assembly helper that switches `%esp`, builds a call frame for `f(arg1)`, clears general-purpose registers, and returns into the target function.
- `_pthread_hijack_asm` and `_wqthread_hijack_asm` are assembly entry shims that normalize kernel/user register arguments into C calls to `pthread_hijack()` and `wqthread_hijack()`.
- `pthread_hijack()` initializes the Valgrind guest state for a newly created pthread, records Mach/pthread identity, maps kernel-allocated stacks when needed, synchronizes with the parent via semaphores, and jumps into the scheduler.
- `wqthread_hijack()` handles Darwin workqueue threads, including both reused workqueue threads and new kernel-created workqueue threads.

## Control Flow

Mach thread-state conversion is flavor-driven. `thread_state_from_vex()` asserts the expected Mach count, then fills either `i386_thread_state_t` or `i386_float_state_t`. `thread_state_to_vex()` performs the reverse conversion after initializing the VEX x86 state for scalar-register loads. Unsupported flavors assert.

For normal hijacked thread startup, `hijack_thread_state()` allocates a Valgrind stack, lays out a fake return address and the `ThreadState *` argument, then overwrites Mach `__eip` and `__esp` so the kernel-created thread runs `start_thread_NORETURN(tst)` instead of the original entry.

For pthread creation, `_pthread_hijack_asm` preserves the original stack pointer and pushes register arguments into a C ABI-compatible frame. `pthread_hijack()` waits for the parent-controlled semaphore, blocks all signals, initializes the guest x86 registers to call `pthread_starter`, records `pthread` and Mach port identity, models kernel-created stack mappings if the client did not provide a stack, signals completion to the parent, and finally calls `start_thread_NORETURN` on the Valgrind stack via `call_on_new_stack_0_1()`.

For workqueue threads, `_wqthread_hijack_asm` similarly adapts register arguments for `wqthread_hijack()`. The C path acquires the low-level big lock because workqueue entry can happen after a blocking syscall dropped it. It derives whether the thread is reused from Darwin-version-specific flag semantics, locates an existing Valgrind thread for reuse, or allocates a fresh `ThreadState` for a new work item. Reused threads continue through `ML_(wqthread_continue_NORETURN)`, while new ones record mappings and enter `start_thread_NORETURN`.

## Dependencies

This file depends on Mach's i386 thread-state structures and APIs from `<mach/mach.h>`, including `i386_thread_state_t`, `i386_float_state_t`, Mach ports, and semaphores. It also relies on Valgrind core headers for thread state, address-space mapping notifications, scheduler entry points, signal masking, stack allocation, debug output, and syscall wrapping.

Important internal dependencies include `VexGuestX86State`, `LibVEX_GuestX86_initialise()`, `LibVEX_GuestX86_get_eflags()`, `ThreadState`, `VG_(alloc_ThreadState)`, `VG_(get_ThreadState)`, `allocstack()`, `find_stack_segment()`, `ML_(notify_core_and_tool_of_mmap)`, `ML_(sync_mappings)`, `record_named_port()`, `VG_(acquire_BigLock_LL)`, and `VG_(release_BigLock_LL)`.

## Integration Points

The conversion helpers integrate Darwin Mach thread APIs with Valgrind's architecture-neutral `VexGuestArchState`. `pthread_hijack()` and `wqthread_hijack()` integrate Darwin's `bsdthread_create` and workqueue mechanisms with Valgrind's scheduler, stack accounting, memory-map tracking, signal discipline, and tool thread-lifecycle notifications.

The assembly shims are ABI integration points: they assume the Darwin x86 kernel or pthread/workqueue trampoline enters with specific arguments in `%eax`, `%ebx`, `%ecx`, `%edx`, `%edi`, `%esi`, and on the current stack. The workqueue path also embeds Darwin-version-specific knowledge such as reuse-flag interpretation and pthread pointer deltas.

## Risks

Register conversion is incomplete in places: comments call out missing or approximate floating-point state handling, and `x86_thread_state32_to_vex()` does not restore eflags. `build_thread()` contains an explicit `I_die_here`, so any path unexpectedly using it would abort.

The hijack paths are sensitive to stack alignment, calling convention, Mach thread-state layout, and Darwin-version-specific workqueue behavior. The `wqthread_hijack()` comments identify lock-state uncertainty and possible thread-slot reuse hazards around releasing the low-level lock before entering the scheduler. Mapping notifications for kernel-created stacks must match actual kernel layout, or tools may see incorrect addressability/definedness.

Workqueue reuse depends on magic pthread-pointer deltas that vary by Darwin version. Adding a new Darwin version without recalculating those constants will intentionally fail to compile through preprocessor errors.

## Test and Build Signals

Build signals include successful compilation only for `VGP_x86_darwin` with 32-bit Mach i386 thread-state types available, correct assembly symbol names with Darwin leading underscores, and no preprocessor failure for the selected `DARWIN_VERS`.

Runtime signals include successful pthread and workqueue creation under Valgrind, accurate initial guest register state at `pthread_starter` and `wqthread_starter`, correct signal masking until the scheduler takes over, stable mapping notifications for kernel-allocated stacks and guard pages, and no assertions in workqueue reuse checks. Regression tests should stress client-created stacks, kernel-created stacks, reused workqueue threads, and Darwin versions with different workqueue flag/pthread-offset rules.
