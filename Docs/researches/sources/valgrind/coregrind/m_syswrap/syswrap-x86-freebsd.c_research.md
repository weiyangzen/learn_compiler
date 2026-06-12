# Research: sources/valgrind/coregrind/m_syswrap/syswrap-x86-freebsd.c

## Purpose

`syswrap-x86-freebsd.c` implements the 32-bit x86 FreeBSD-specific part of Valgrind's syscall wrapping layer. It handles x86 stack switching, simulated descriptor tables for thread-local storage, selected FreeBSD syscall wrappers, context save/restore helpers, and `thr_new` thread creation so FreeBSD threads run through Valgrind's scheduler with correct guest register, TLS, stack, and memory-access metadata.

The file is guarded by `VGP_x86_freebsd`. It shares concepts with the x86 Linux wrapper, but adapts them to FreeBSD APIs such as `sysarch`, `thr_new`, FreeBSD `ucontext_t`, `mcontext`, `rfork`, cpuset/domain syscalls, and FreeBSD's syscall result conventions.

## Important APIs and Data Structures

- `ML_(call_on_new_stack_0_1)` is an assembly helper that switches to a supplied stack, pushes `arg1`, a return address, and function pointer, clears general-purpose registers, and returns into the function.
- The disabled `do_syscall_clone_x86_freebsd()` and `do_rfork()` block documents a clone/rfork-style thread path but is not compiled because it is wrapped in `#if 0`.
- `translate_to_hw_format()` builds an x86 `VexGuestX86SegDescr` from a FreeBSD TLS base pointer, creating a flat read/write user descriptor or clearing the entry for a null base.
- `alloc_zeroed_x86_GDT()`, `alloc_zeroed_x86_LDT()`, `copy_LDT_from_to()`, `copy_GDT_from_to()`, and `deallocate_LGDTs_for_thread()` manage per-thread simulated descriptor tables stored in `VexGuestX86State::guest_GDT` and `guest_LDT`.
- `sys_set_thread_area()` and `sys_get_thread_area()` implement simulated TLS descriptor installation and lookup for FreeBSD x86.
- `x86_setup_LDT_GDT()` copies descriptor-table state from parent to child threads, and `VG_(cleanup_thread)()` frees per-thread descriptor-table storage.
- `PRE(sys_sysarch)` handles x86 `sysarch` commands such as `VKI_I386_SET_GSBASE`, `VKI_I386_GET_GSBASE`, and `VKI_I386_GET_XFPUSTATE` directly inside Valgrind.
- `restore_mcontext()` and `fill_mcontext()` convert between FreeBSD `struct vki_mcontext` and Valgrind's `VexGuestX86State`.
- `PRE(sys_getcontext)`, `PRE(sys_setcontext)`, and `PRE(sys_swapcontext)` emulate context APIs without letting the kernel overwrite Valgrind's guest state machinery.
- `PRE(sys_thr_new)` creates a new Valgrind thread around FreeBSD `thr_new`, sets up TLS, guest stack, trampoline entry, and tool notifications.
- Additional wrappers cover 64-bit-offset I/O, `mmap`, `sendfile`, cpuset/domain calls, `procctl`, `wait6`, `mknodat`, `kexec_load`, and fake signal return handling.

## Control Flow

Descriptor-table setup is lazy. A thread starts with null GDT/LDT pointers unless inherited from a parent. `sys_set_thread_area()` allocates a GDT if needed, chooses a descriptor slot when the caller passes `-1`, rejects invalid slot zero or out-of-range indices, encodes the base with `translate_to_hw_format()`, and writes the chosen index back. `sys_get_thread_area()` allocates a GDT if needed and reconstructs the base address from descriptor bitfields.

`PRE(sys_sysarch)` intercepts `I386_SET_GSBASE` by reading the requested base pointer, setting guest `%gs` to the user GS selector, and calling the simulated thread-area setter instead of allowing the kernel to perform the operation. `I386_GET_GSBASE` marks the destination as written and retrieves the simulated base. Unsupported commands either return errors or call `VG_(unimplemented)`.

Context APIs are handled inside the pre-wrapper. `getcontext` writes a user context from the current guest registers and signal mask, forces a success return in the saved `eax/edx` state, and marks carry clear. `setcontext` validates the user context, restores guest registers and signal masks, sets `SfNoWriteResult`, and requests signal polling. `swapcontext` combines those two flows by saving the outgoing context and restoring the incoming one.

`PRE(sys_thr_new)` allocates a child `ThreadState`, copies parent guest and shadow state, clears child return registers and carry, copies descriptor tables, inherits signal masks, records the client stack range from `thr_param`, notifies tools of thread creation, installs TLS into the child GDT, sets guest `%gs`, constructs the client entry frame for `tp.start_func(tp.arg)`, then rewrites the kernel `thr_param` so the real kernel thread starts on Valgrind's stack at `ML_(start_thread_NORETURN)`. If the kernel syscall fails, the child resources are cleaned and an exit notification is emitted.

Most syscall wrappers follow Valgrind's standard PRE/POST pattern: declare register reads with `PRE_REG_READ*`, validate file descriptors using `ML_(fd_allowed)` or `ML_(fd_at_check_allowed)`, describe user memory reads/writes using `PRE_MEM_*`, set blocking flags where needed, and perform `POST_MEM_WRITE` after successful kernel writes.

## Dependencies

The file depends on FreeBSD-specific virtual kernel interface definitions such as syscall numbers, `vki_thr_param`, `vki_mcontext`, `vki_ucontext`, `vki_iovec`, `vki_sf_hdtr`, cpuset/domain types, `vki_procctl_*` structures, and FreeBSD errno/result conventions. It also uses Valgrind core thread-state, scheduler, signal, stack-registration, address-space, syscall, and tool-notification APIs.

Descriptor-table support depends on VEX x86 descriptor structures and guest fields: `VexGuestX86SegDescr`, `VEX_GUEST_X86_GDT_NENT`, `VEX_GUEST_X86_LDT_NENT`, `guest_GDT`, `guest_LDT`, and segment-register fields such as `guest_GS`. Signal/context support depends on `LibVEX_GuestX86_get_eflags()` and `LibVEX_GuestX86_put_eflag_c()`.

## Integration Points

This wrapper integrates FreeBSD's x86 TLS mechanisms with Valgrind's simulated x86 segmentation model. It also connects `thr_new` to the Valgrind scheduler by replacing the kernel-visible thread start function and stack with Valgrind's trampoline while preserving the client-visible entry function and stack inside guest state.

The PRE/POST wrappers integrate FreeBSD-specific syscall ABI details into the core syscall dispatcher. They supply memory-checking metadata to tools, enforce Valgrind file-descriptor policy, register client stacks with `VG_(register_stack)`, and coordinate tool thread-lifecycle callbacks through `VG_TRACK(pre_thread_ll_create)` and `VG_TRACK(pre_thread_ll_exit)`.

## Risks

Several comments identify incomplete or fragile areas. `rfork()` is not implemented; `RFSPAWN` returns `EINVAL` to encourage fallback while other uses return `ENOSYS`. The file-level TODO notes that interrupted syscall result assignment may not update shadow state. `restore_mcontext()` restores only the carry flag from `eflags` and explicitly notes missing support for other flags. Floating-point state in `fill_mcontext()` is not filled beyond indicating no owned FP state.

TLS and descriptor-table simulation is architecture-sensitive. Incorrect selector indices, descriptor bit encodings, or GDT lifetime could break `%gs`-based TLS or dynamic loader behavior. A comment in `VG_(cleanup_thread)()` notes suspicion that FreeBSD runtime linker code may still use GDT-backed TCB data around thread exit.

Several wrappers have apparent argument-label or size hazards that tests should cover, including cpuset/domain POST argument positions and complex `procctl` mixed read/write structures. The `kexec_load` wrapper has a FIXME saying segment buffer fields are not checked.

## Test and Build Signals

Build signals include successful compilation under `VGP_x86_freebsd`, valid inline assembly for i386, complete FreeBSD `vki_*` structure definitions, and no prototype or macro mismatches in the PRE/POST wrapper declarations.

Runtime signals include correct TLS behavior for `sysarch(I386_SET_GSBASE)`, `sysarch(I386_GET_GSBASE)`, and `thr_new`; successful creation and teardown of FreeBSD threads under Valgrind; correct `getcontext`, `setcontext`, and `swapcontext` behavior; accurate Memcheck addressability reports for vectored I/O, `sendfile`, cpuset/domain, `wait6`, and `procctl`; and clean cleanup of per-thread GDT/LDT allocations at thread exit. Negative tests should verify `rfork` fallback behavior, bad TLS pointers, invalid descriptor indices, invalid file descriptors, and failed `thr_new` cleanup.
