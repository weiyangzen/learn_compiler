# Research: sources/valgrind/coregrind/m_syswrap/syswrap-x86-linux.c

## Purpose

`syswrap-x86-linux.c` is the 32-bit x86 Linux syscall-wrapper implementation for Valgrind. It provides x86-specific stack-switching and `clone` assembly glue, simulates Linux LDT/GDT behavior for segmented addressing and TLS, implements wrappers for syscalls whose ABI or memory effects are x86-specific, and exposes the x86 Linux syscall dispatch table used by Valgrind's core syscall machinery.

The file is compiled only for `VGP_x86_linux`. It is tightly coupled to the i386 Linux syscall ABI, where syscall numbers and arguments are passed through x86 registers and some legacy syscalls use packed memory argument blocks or page-based offsets.

## Important APIs and Data Structures

- `ML_(call_on_new_stack_0_1)` switches stacks in assembly, aligns the new stack, builds a call frame for `f(arg1)`, clears general-purpose registers, and transfers control with `ret`.
- `do_syscall_clone_x86_linux` is an assembly helper for raw `clone`. It arranges the child stack, invokes `int $0x80`, calls the requested child function in the child path, and exits with the function result.
- `translate_to_hw_format()` converts Linux `vki_modify_ldt_t` user descriptors into `VexGuestX86SegDescr` entries using Linux kernel descriptor encoding rules.
- `alloc_system_x86_GDT()`, `alloc_zeroed_x86_LDT()`, `copy_LDT_from_to()`, `copy_GDT_from_to()`, and `deallocate_LGDTs_for_thread()` manage simulated descriptor tables referenced by `VexGuestX86State::guest_GDT` and `guest_LDT`.
- `read_ldt()`, `write_ldt()`, and `sys_modify_ldt()` implement `modify_ldt` without passing the syscall to the kernel.
- `ML_(x86_sys_set_thread_area)()` and `sys_get_thread_area()` implement Linux x86 TLS descriptor installation and retrieval for `set_thread_area` and `get_thread_area`.
- `VG_(cleanup_thread)()` releases descriptor-table resources, and `ML_(x86_setup_LDT_GDT)()` inherits/copies LDT/GDT state during thread creation.
- PRE/POST wrappers implement x86-specific behavior for `old_select`, `sigreturn`, `rt_sigreturn`, `modify_ldt`, `set_thread_area`, `get_thread_area`, `ptrace`, `old_mmap`, `mmap2`, `stat64` family, `sigsuspend`, `vm86old`, `vm86`, and variant syscall 223.
- `syscall_table[]` maps i386 Linux syscall numbers to generic, Linux-generic, or x86-specific wrapper entries. `ML_(get_linux_syscall_entry)()` returns a table entry for a syscall number.

## Control Flow

Thread startup helpers run below normal C ABI assumptions. `ML_(call_on_new_stack_0_1)` loads a supplied stack, reserves alignment padding, pushes the argument, return address, and target function, clears registers, and returns into the target. `do_syscall_clone_x86_linux` preserves callee-sensitive registers, constructs a child stack containing the child function and argument, loads Linux clone arguments into `%eax/%ebx/%ecx/%edx/%esi/%edi`, invokes `int $0x80`, and distinguishes parent/error from child by testing `%eax`.

LDT/GDT simulation is lazy. `read_ldt()` returns zero length if the thread has no LDT, otherwise copies up to the requested byte count from the simulated table. `write_ldt()` validates descriptor size, entry number, and invalid contents combinations, allocates the LDT if needed, and installs the descriptor. `sys_modify_ldt()` gates valid functions, validates user memory with `ML_(safe_to_deref)`, and dispatches to read or write handlers.

`ML_(x86_sys_set_thread_area)()` validates the user descriptor, lazily creates a system GDT seeded from current real `%ds`, `%ss`, and `%cs`, picks a free nonzero entry when requested, writes the descriptor, and uses `VG_TRACK` calls around the writeback of `info->entry_number`. `sys_get_thread_area()` reverses descriptor bitfields into a `vki_modify_ldt_t`. `ML_(x86_setup_LDT_GDT)()` copies a parent's LDT and GDT for a child when present, otherwise leaves child descriptor pointers null.

Signal-return wrappers do not let the kernel perform the state transition. `PRE(sys_sigreturn)` and `PRE(sys_rt_sigreturn)` adjust guest `%esp` to the start of the signal frame, fix restart state, call `VG_(sigframe_destroy)` with the non-RT or RT frame flavor, set `SfNoWriteResult`, report success, and request signal polling.

Memory-oriented wrappers describe legacy i386 ABI layouts. `old_select` reads a pointer to a five-word argument structure and then marks fd-set/timeval memory. `old_mmap` reads a six-word memory block and calls `ML_(generic_PRE_sys_mmap)`. `sys_mmap2` accepts register arguments but scales the page-unit offset by 4096 before calling the generic mmap helper. The `stat64` family marks pathname reads and output `vki_stat64` writes. `ptrace` switches on request code to mark the correct input/output structures and delegates regset handling to Linux helpers.

The syscall table is the final dispatch path: x86-specific wrappers are entered through `PLAX_` or `PLAXY`, generic wrappers through `GEN*`, and Linux-generic wrappers through `LIN*`. `ML_(get_linux_syscall_entry)()` performs bounds checking and treats table entries with null `before` hooks as missing.

## Dependencies

The file depends on Valgrind core basics, virtual kernel interface definitions, x86 VEX guest state, signal-frame destruction, syscall result/status macros, scheduler/thread state, and Linux syscall number definitions. It includes generic syscall wrappers, Linux-specific wrappers, Linux variant wrappers, and the main syswrap declarations.

Important VEX and core dependencies include `VexGuestX86SegDescr`, `vki_modify_ldt_t`, `VEX_GUEST_X86_GDT_NENT`, `VEX_GUEST_X86_LDT_NENT`, `LibVEX_GuestX86_put_eflags()`, `VG_TRACK`, `ML_(safe_to_deref)`, `ML_(generic_PRE_sys_mmap)`, `VG_(sigframe_destroy)`, and the `WRAPPER_ENTRY_*` syscall table macros.

## Integration Points

The LDT/GDT code connects Linux x86 segmentation and TLS syscalls to Valgrind's VEX address translation model. The signal-return wrappers connect Linux signal trampoline execution with Valgrind's synthetic signal frames. The mmap/select/stat/ptrace wrappers connect legacy i386 syscall ABI shapes to Valgrind's generic memory-checking annotations.

The syscall table integrates all x86 Linux syscall numbers into the core Linux syscall dispatcher. It mixes wrappers defined in this file with generic and Linux-generic wrappers, including newer i386 syscall numbers for time64, io_uring, Landlock, mount APIs, LSM attributes, and other Linux interfaces when corresponding generic wrappers exist.

## Risks

LDT/GDT simulation is correctness-critical for programs using segmentation, TLS, Wine-like code, or unusual `modify_ldt` behavior. Descriptor encoding must match Linux kernel rules, and the file's own comments note conceptual limitations when switching temporarily to native execution because the real LDT is not synchronized with the simulated one.

Signal-return wrappers depend on exact i386 signal-frame stack layout. The code comments explicitly question why `%esp` adjustment differs between legacy and RT signal returns. A wrong adjustment can restore the wrong frame or corrupt guest state.

Legacy ABI wrappers must preserve argument ordering and memory sizes exactly. Mistakes in packed argument reading, page-offset scaling, `ptrace` request handling, or `stat64` buffer sizes can cause false positives/negatives in memory tools or incorrect syscall behavior. Syscall table maintenance is also risky because missing or stale entries silently become unsupported syscalls.

The file-level TODO warns that interrupted syscall return-result assignments may not update shadow state. Variant syscall 223 is only meaningful for the bproc kernel variant and otherwise intentionally fails with `ENOSYS`.

## Test and Build Signals

Build signals include successful i386 Linux compilation, valid inline assembly for both stack switching and raw clone, correct availability of `__NR_*` syscall numbers used by the table, and matching VEX descriptor sizes asserted as eight bytes.

Runtime signals include correct TLS behavior for `set_thread_area`, `get_thread_area`, and `modify_ldt`; successful thread creation through Linux clone paths that rely on these helpers; correct signal handling and return from both old and RT signal frames; accurate Memcheck annotations for `old_select`, `old_mmap`, `mmap2`, `ptrace`, `stat64`, and `vm86`; and no descriptor-table leaks after thread cleanup. Syscall-table validation should include representative low, legacy, time64, and high-number i386 syscalls plus unsupported entries returning the expected missing-wrapper behavior.
