# Research: sources/valgrind/coregrind/m_syswrap/syswrap-amd64-solaris.c

## Purpose
This file implements AMD64 Solaris architecture-specific support for Valgrind's syscall and context machinery. It supplies stack switching, initial thread context setup, and save/restore of machine context between VEX guest state and Solaris `ucontext_t`.

## Important APIs/Data Structures
The main APIs are `ML_(call_on_new_stack_0_1)`, `ML_(setup_start_thread_context)`, `ML_(save_machine_context)`, and `ML_(restore_machine_context)`. It manipulates `ThreadState`, `VexGuestAMD64State`, `vki_ucontext_t`, `uc_mcontext.gregs`, and `struct vki_fpchip_state`. It also uses Solaris-specific macros such as `VKI_REG_RIP`, `VKI_REG_FSBASE`, `VKI_UC_GUEST_CC_OP`, and `VKI_UC_GUEST_RFLAGS_CHECKSUM`.

## Control Flow
The assembly stack switch sets `%rsp`, moves the first target argument into `%rdi`, clears other general registers, and returns into the target function. `ML_(setup_start_thread_context)` clears a `ucontext_t`, blocks all signals, prepares an aligned Valgrind stack, and sets RIP/RSP/RDI so the new context starts in `ML_(start_thread_NORETURN)`. `ML_(save_machine_context)` copies general registers, segment defaults, FS base, RFLAGS, VEX condition-code internals, and FPU/XMM state into the Solaris context while sending `VG_TRACK` copy/write notifications. `ML_(restore_machine_context)` conditionally restores CPU and FPU state based on `uc_flags`, preserves the ID flag behavior, validates condition-code checksum data, and uses `fxrstor` for FP state.

## Dependencies
Dependencies include `libvex_guest_offsets.h`, VEX AMD64 flag/FXSAVE/FXRSTOR APIs, core debug logging, libc helpers, signal helpers, tool interface tracking, generic wrappers, and Solaris wrapper definitions. The file is guarded by `VGP_amd64_solaris`.

## Integration Points
This code supports Solaris `getcontext`, `setcontext`, signal delivery, and thread startup paths implemented in the surrounding Solaris syswrap layer. `VG_TRACK` calls connect register/memory state transfers to tools that track definedness and origins. The context checksum mechanism integrates with Solaris-specific preservation of VEX condition-code state across user-visible contexts.

## Risks
Restoring RFLAGS is approximate if the saved VEX condition-code checksum does not match, which can lose precise lazy condition-code state. The file explicitly states Valgrind does not support moves from/to AMD64 segment registers and uses kernel-start defaults for some segment values. FPU restore can produce `VexEmNote` errors that are reported but not otherwise recovered.

## Test/Build Signals
Build signals include Solaris AMD64 compilation with correct `vki_ucontext_t` layout and register constants. Runtime signals should include `getcontext/setcontext` round trips, signal-handler context restore, FP/SIMD state save/restore, FS base preservation, condition-code checksum restoration, and thread-start context validation.
