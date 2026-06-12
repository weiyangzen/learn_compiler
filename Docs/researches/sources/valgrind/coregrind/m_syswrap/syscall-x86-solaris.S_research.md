# Research: sources/valgrind/coregrind/m_syswrap/syscall-x86-solaris.S

## Purpose
This file implements 32-bit x86 Solaris syscall trampolines for Valgrind. It contains a normal syscall helper and a special `door_return` helper that must run the syscall on the client stack because the Solaris kernel writes door-return data directly there.

## Important APIs/Data Structures
The exported functions are `ML_(do_syscall_for_client_WRK)` and `ML_(do_syscall_for_client_dret_WRK)`. Both take syscall number, guest state, syscall mask, post mask, and a carry-flag output pointer. Macros `ESTABLISH_STACKFRAME`, `UNBLOCK_SIGNALS`, `REBLOCK_SIGNALS`, and `SIMPLE_RETURN` define common scaffolding. The file exports checkpoint symbols for normal syscalls and DRET-specific symbols: `ML_(blksys_setup_DRET)`, `ML_(blksys_complete_DRET)`, `ML_(blksys_committed_DRET)`, and `ML_(blksys_finished_DRET)`.

## Control Flow
The normal helper establishes a frame, saves `ebx`, unblocks signals with `sigprocmask` via `int 0x91`, copies up to eight guest stack arguments plus return address to the real stack, loads the syscall number into `eax`, and traps with `int 0x91`. It commits `eax`, `edx`, and carry to guest state, then restores the post mask and returns. The DRET helper follows the same signal-mask pattern but switches `esp` and `ebp` to client values before the syscall, then commits `eax`, `edx`, `esp`, `ebp`, and carry before switching back to Valgrind's stack.

## Dependencies
The file depends on `pub_core_basics_asm.h`, `pub_core_vkiscnums_asm.h`, and `libvex_guest_offsets.h`. It is compiled only for `VGP_x86_solaris`, uses Solaris `int 0x91`, and assumes `VKI_SIG_SETMASK == 3`.

## Integration Points
The regular and DRET checkpoint symbols integrate with Solaris-specific syscall interruption fixup. The DRET helper is especially tied to door syscall handling because it intentionally lets the kernel mutate the client stack and then commits those stack register changes to VEX guest state.

## Risks
Carry flag preservation is explicitly fragile: comments warn not to add flag-changing instructions or function calls between the syscall and carry capture / reblock ranges. `door_return` clears or changes client `ebp`, so the helper uses saved `ebx` to address the original Valgrind frame after the trap. Any stack layout change can break argument access and signal repair.

## Test/Build Signals
Build signals include successful x86 Solaris assembly and exported normal and DRET checkpoint symbols. Runtime signals should include ordinary syscall interruption, DRET interruption, carry-flag error propagation, post-mask restoration, and tests that verify `ESP`/`EBP` are committed correctly after `door_return`.
