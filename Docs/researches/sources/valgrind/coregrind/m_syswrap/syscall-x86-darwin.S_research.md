# Research: sources/valgrind/coregrind/m_syswrap/syscall-x86-darwin.S

## Purpose
This file implements 32-bit x86 Darwin syscall trampolines for Valgrind. Darwin has multiple syscall classes, so the file emits separate helpers for Unix, Mach, and machine-dependent syscalls while preserving signal-mask and interruption semantics.

## Important APIs/Data Structures
The key exported functions are `ML_(do_syscall_for_client_unix_WRK)`, `ML_(do_syscall_for_client_mach_WRK)`, and `ML_(do_syscall_for_client_mdep_WRK)`. Each accepts syscall number, guest state, syscall mask, post mask, ignored signal-set size, and a carry-flag output pointer. The macro `DO_SYSCALL` generates class-specific code. The file exports class-specific checkpoint symbols such as `ML_(blksys_setup_MACH)`, `ML_(blksys_restart_MDEP)`, and `ML_(blksys_finished_UNIX)`.

## Control Flow
Each generated helper establishes an `ebp` frame, aligns the stack, calls `__pthread_sigmask(SIG_SETMASK, sysmask, postmask)` through `int 0x80`, copies up to eight client stack arguments plus the guest return address from simulated `ESP` onto the real stack, then loads the syscall number into `eax`. The actual trap is selected by class: Unix uses `int 0x80`, Mach uses `int 0x81`, and machine-dependent uses `int 0x82`. After the trap, `eax` and `edx` are committed to the guest state; Unix also saves the carry flag through the supplied `UChar* cflag`. The helper then restores the post mask, returns zero on success, or returns `0x8000 | error` on sigmask failure.

## Dependencies
It depends on `pub_core_basics_asm.h`, `pub_core_vkiscnums_asm.h`, and `libvex_guest_offsets.h`. The Darwin-specific syscall mask operation uses `__NR___pthread_sigmask` and `VKI_SIG_SETMASK == 3`. Guest register access uses x86 offsets such as `OFFSET_x86_ESP`, `OFFSET_x86_EAX`, and `OFFSET_x86_EDX`.

## Integration Points
The Darwin syscall wrapper layer chooses the correct helper according to syscall class. The class-specific `blksys_*` address exports let the signal fixup code classify interruptions separately for Unix, Mach, and MDEP traps. The carry flag output integrates with Darwin's syscall result encoding, where carry distinguishes errors for Unix syscalls.

## Risks
The helper assumes no more than eight stack arguments plus a return address. Because the code intentionally preserves carry flag state between the syscall and `setc`, adding flag-affecting instructions in that window would break error reporting. The `.data` checkpoint table is writable rather than rodata, which is consistent with the file but means symbol placement differs from some other trampolines.

## Test/Build Signals
Build signals include successful 32-bit Darwin assembly and exported labels for all three syscall classes. Runtime tests should cover Unix syscall success and error carry behavior, Mach syscall dispatch, signal interruption during each class, and correct restoration of `postmask` after a syscall.
