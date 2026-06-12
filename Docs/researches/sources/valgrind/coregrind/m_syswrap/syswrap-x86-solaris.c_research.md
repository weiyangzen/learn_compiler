# Research: sources/valgrind/coregrind/m_syswrap/syswrap-x86-solaris.c

## Purpose

`syswrap-x86-solaris.c` implements the 32-bit x86 Solaris-specific portions of Valgrind's syscall wrapping and context-management layer. It provides x86 stack-switching glue, constructs startup contexts for Valgrind-managed threads, saves and restores Solaris `ucontext_t` machine state from VEX guest state, manages the Solaris x86 GDT entry used for the lightweight-process `%gs` thread pointer, and wraps Solaris 64-bit-file and resource-limit syscalls with Valgrind memory/file-descriptor annotations.

The file is compiled only for `VGP_x86_solaris` and assumes little-endian 32-bit x86 for ABI-sensitive operations such as `mmap64` offset reconstruction and segment-register handling.

## Important APIs and Data Structures

- `ML_(call_on_new_stack_0_1)` is an i386 assembly stack-switch helper that pushes alignment padding, the argument, return address, and function pointer, clears general-purpose registers, and transfers control with `ret`.
- `ML_(setup_start_thread_context)()` initializes a Solaris `vki_ucontext_t` so a new thread starts at `ML_(start_thread_NORETURN)` with `ThreadState *` as its parameter and all signals blocked.
- `ML_(save_machine_context)()` writes guest CPU, segment, eflags, x87, MXCSR, and XMM state into Solaris `ucontext_t`/`mcontext` structures while issuing `VG_TRACK` memory-definition events.
- `ML_(restore_machine_context)()` reads CPU/FPU state back from `ucontext_t` into `VexGuestX86State`, including special handling when the Solaris thread pointer is passed in the otherwise unused `ESP` mcontext field.
- `ML_(setup_gdt)()`, `ML_(cleanup_gdt)()`, and `ML_(update_gdt_lwpgs)()` allocate, free, and update the per-thread simulated GDT entry used for Solaris `LWPGS` `%gs` TLS.
- PRE/POST wrappers implement x86 Solaris variants for `fstatat64`, `openat64`, `llseek32`, `mmap64`, `stat64`, `lstat64`, `fstat64`, `statvfs64`, `fstatvfs64`, `setrlimit64`, `getrlimit64`, `pread64`, `pwrite64`, and `open64`.
- `do_statvfs64_post()` marks individual `statvfs64` fields and variable-length strings as written after successful statvfs calls.

## Control Flow

Thread startup starts with `ML_(setup_start_thread_context)()`. It zeroes the provided `ucontext`, sets CPU and signal-mask flags, fills the signal mask to block everything, verifies that the Valgrind stack is 16-byte aligned, builds a small call frame containing a bogus return and `ThreadState *`, points `VKI_EIP` at `ML_(start_thread_NORETURN)`, points `VKI_UESP` at the frame, and copies the current real segment selectors into the new context.

Context saving is field-by-field. `ML_(save_machine_context)()` writes scalar registers from `tst->arch.vex` to Solaris gregs, tells tools when bytes come from guest registers versus synthetic zeros, stores segment selectors with lower-16-bit precision, computes eflags from VEX condition-code state, and then stashes full `CC_OP`, `CC_NDEP`, `CC_DEP1`, and `CC_DEP2` into unused ucontext fields with a checksum. It then exports x87 state through `LibVEX_GuestX86_get_x87()`, MXCSR through `LibVEX_GuestX86_get_mxcsr()`, and all eight XMM registers.

Context restore mirrors that process when `VKI_UC_CPU` or `VKI_UC_FPU` flags are set. It copies gregs back to guest registers and shadow metadata, optionally interprets `VKI_ESP` as a new Solaris thread pointer and calls `ML_(update_gdt_lwpgs)()`, restores segment selectors, and reconstructs eflags. If the ucontext still contains the checksum written by `save_machine_context`, it restores the full VEX condition-code tuple; otherwise it falls back to approximate state derived from eflags. FPU restore imports x87, MXCSR, and XMM state through LibVEX helpers and reports invalid restore notes to the user.

GDT management is explicit. `ML_(setup_gdt)()` allocates a zeroed per-thread GDT. `ML_(update_gdt_lwpgs)()` constructs or clears the `VKI_GDT_LWPGS` descriptor based on `tst->os_state.thrptr`, writes it into the simulated GDT, sets guest `%gs` to `VKI_LWPGS_SEL`, and marks `%gs` as written.

Syscall wrappers declare register reads and user memory effects, validate file descriptors for strict Solaris behavior, and delegate memory-map setup to `ML_(generic_PRE_sys_mmap)`. `sys_setrlimit64` intercepts selected resources (`NOFILE`, `DATA`, and main-thread `STACK`) to maintain Valgrind's internal limits without necessarily passing the syscall through. `sys_getrlimit64` post-adjusts returned limits to Valgrind's tracked values.

## Dependencies

The file depends on Solaris virtual kernel interface structures such as `vki_ucontext_t`, `vki_mcontext`, `vki_stat64`, `vki_statvfs64`, `vki_rlimit64`, Solaris gregs indices, GDT selector constants, and Solaris open/mmap/resource-limit flags. It also uses `libvex_guest_offsets.h` for guest-register offsets used by `VG_TRACK`.

Core dependencies include Valgrind thread state, address-space and syscall helpers, file-descriptor policy, malloc/free, signals, options, tool interface tracking, and LibVEX x86 state conversion helpers: `LibVEX_GuestX86_get_eflags()`, `LibVEX_GuestX86_put_eflags()`, `LibVEX_GuestX86_get_x87()`, `LibVEX_GuestX86_put_x87()`, `LibVEX_GuestX86_get_mxcsr()`, and `LibVEX_GuestX86_put_mxcsr()`.

## Integration Points

The context save/restore functions integrate Solaris `getcontext`/`setcontext`-style machine contexts with Valgrind's guest state and memory-definedness tracking. The checksum-backed condition-code storage is an integration contract with Solaris ucontext layouts: unused fields are used to preserve VEX condition-code precision across a save/restore round trip.

The GDT/LWPGS helpers integrate Solaris libc/kernel thread-pointer conventions with VEX's simulated x86 segmentation. The 64-bit-file syscall wrappers integrate Solaris x86 ABI variants with Valgrind's generic mmap and file-descriptor tracking, including open-file recording when `--track-fds` is enabled.

## Risks

The save/restore path depends on exact Solaris `ucontext_t`, `mcontext`, and `fpchip_state` layouts. It assumes unused fields remain available for VEX condition-code preservation; user code that modifies those fields can force approximate eflags restoration. The x87 export comment notes that x87 uses 80-bit registers while VEX tracks only 64-bit values, so definedness tracking has to approximate the upper bytes.

`sys_mmap64` explicitly assumes little-endian argument ordering and fails compilation otherwise. Offset reconstruction uses type punning from `ULong` to `Off64T`, so ABI and compiler assumptions matter. GDT update correctness is critical for `%gs` TLS; missing `ML_(setup_gdt)()` or stale `thrptr` values would break thread-local access.

Resource-limit wrappers intentionally override or constrain kernel behavior to preserve Valgrind-managed limits. Incorrect limit synchronization can affect file descriptor allocation, data limits, or main-thread stack accounting.

## Test and Build Signals

Build signals include successful `VGP_x86_solaris` compilation, available Solaris gregs and fpchip definitions, `VG_LITTLEENDIAN` for `mmap64`, and correct guest offset constants for all tracked x86 registers.

Runtime signals include correct startup of new Solaris threads through `ML_(setup_start_thread_context)`, lossless save/restore of general registers, segment registers, `%gs` thread pointer, SSE/MXCSR, and as much x87 state as VEX can represent; successful checksum restoration of VEX condition-code fields after Valgrind-created contexts; accurate Memcheck annotations for stat/open/pread/pwrite/statvfs/resource-limit syscalls; correct file-descriptor tracking for `open64` and `openat64`; and stable behavior when clients call `setrlimit64` for `NOFILE`, `DATA`, and main-thread `STACK`.
