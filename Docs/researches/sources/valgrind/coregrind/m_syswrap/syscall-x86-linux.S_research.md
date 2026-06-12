# Research: sources/valgrind/coregrind/m_syswrap/syscall-x86-linux.S

## Purpose
This file implements the 32-bit x86 Linux syscall execution helper used by Valgrind's syscall wrapper core. It runs a client syscall with the client's temporary syscall signal mask installed, then restores Valgrind's post-syscall mask and commits the kernel result to guest state.

## Important APIs/Data Structures
The exported API is `ML_(do_syscall_for_client_WRK)(Int syscallno, void* guest_state, const vki_sigset_t* sysmask, const vki_sigset_t* postmask, Int sigsetSzB)`. It uses `OFFSET_x86_EBX`, `OFFSET_x86_ECX`, `OFFSET_x86_EDX`, `OFFSET_x86_ESI`, `OFFSET_x86_EDI`, `OFFSET_x86_EBP`, and `OFFSET_x86_EAX` to move guest state into real registers and commit the return value. The exported `ML_(blksys_setup)`, `ML_(blksys_restart)`, `ML_(blksys_complete)`, `ML_(blksys_committed)`, and `ML_(blksys_finished)` symbols record label addresses.

## Control Flow
The helper saves callee-saved registers and computes a fixed frame size for argument access. Label `1` performs `rt_sigprocmask(SIG_SETMASK, sysmask, postmask, sigsetSzB)` via `int 0x80`. It then loads syscall arguments from guest registers into real Linux x86 syscall registers and overwrites `eax` with the explicit syscall number argument. Label `2` executes the client syscall. Label `3` stores the `eax` result into guest `EAX`. Label `4` restores `postmask` using `rt_sigprocmask`. Label `5` returns zero, and label `7` negates and masks a sigprocmask error before returning `0x8000 | error`.

## Dependencies
It depends on `pub_core_basics_asm.h`, `pub_core_vkiscnums_asm.h`, and `libvex_guest_offsets.h`, and is compiled only under `VGP_x86_linux`. It relies on the Linux i386 `int 0x80` ABI with syscall number in `eax` and arguments in `ebx`, `ecx`, `edx`, `esi`, `edi`, and `ebp`.

## Integration Points
The helper is the low-level target for the Linux x86 syscall wrapper driver. The `blksys_*` symbols are part of the contract with signal handling, allowing `VG_(fixup_guest_state_after_syscall_interrupted)` to determine whether the syscall should be restarted, considered committed, or left untouched.

## Risks
The code writes back only `EAX`; any special return convention must be handled elsewhere. The CFI directives appear to repeat `%esi` in several `.cfi_offset` entries despite saving different registers, which may affect unwinding/debuggability even if syscall execution works. The exact label ranges must remain stable relative to signal-mask and result-commit side effects.

## Test/Build Signals
Useful build signals include successful 32-bit Linux assembly and no executable-stack regression. Runtime verification should include interrupted syscalls, restartable blocking syscalls, failing syscalls, and signal-mask restoration after both successful and failed client syscalls.
