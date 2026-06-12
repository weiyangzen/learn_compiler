# Research: sources/valgrind/coregrind/m_syswrap/syscall-riscv64-linux.S

## Purpose
This file provides the RISC-V 64 Linux assembly helper that executes a client syscall while temporarily installing the client thread's syscall-time signal mask. It is compiled only under `VGP_riscv64_linux` and implements `ML_(do_syscall_for_client_WRK)`, the low-level bridge between Valgrind's syscall wrapper driver and the host kernel `ecall` ABI.

## Important APIs/Data Structures
The main exported API is `UWord ML_(do_syscall_for_client_WRK)(Int syscallno, void* guest_state, const vki_sigset_t* sysmask, const vki_sigset_t* postmask, Int nsigwords)`. The function reads guest syscall arguments from the VEX guest state offsets in `libvex_guest_offsets.h`: `OFFSET_riscv64_x10` through `OFFSET_riscv64_x15`. It writes the syscall return value back to guest `x10`. The file also exports `ML_(blksys_setup)`, `ML_(blksys_restart)`, `ML_(blksys_complete)`, `ML_(blksys_committed)`, and `ML_(blksys_finished)` as rodata addresses.

## Control Flow
The helper saves callee-saved registers, return address, and all five C arguments on a 144-byte stack frame. Label `1` starts the interrupt-classification range and performs `rt_sigprocmask(SIG_SETMASK, sysmask, postmask, nsigwords)` via `ecall`. It then reloads the guest state pointer, loads the syscall number into `a7`, loads up to six syscall arguments from guest `x10` to `x15`, and executes the client syscall at label `2`. Label `3` commits the kernel result from `a0` into guest `x10`. Label `4` restores the post-syscall signal mask with another `rt_sigprocmask`. Label `5` returns success. Label `7` is intended as the sigprocmask failure path returning `0x8000 | error`.

## Dependencies
It depends on `pub_core_basics_asm.h` for Valgrind assembly macros and `MARK_STACK_NO_EXEC`, `pub_core_vkiscnums_asm.h` for `__NR_rt_sigprocmask`, and `libvex_guest_offsets.h` for guest register layout. The syscall ABI depends on Linux RISC-V conventions: syscall number in `a7`, arguments in `a0`-`a5`, and result in `a0`.

## Integration Points
The rodata `blksys_*` addresses are consumed by `VG_(fixup_guest_state_after_syscall_interrupted)` to determine whether a signal arrived before, during, after, or after committing a syscall. The C syscall wrapper driver calls `ML_(do_syscall_for_client_WRK)` after PRE wrappers have validated and transformed arguments, and expects result commitment in the guest state.

## Risks
The error branch after the second sigprocmask uses `bltz x0, 7f`, which can never branch because `x0` is always zero; this means postmask failure would not be reported by this instruction as written. The helper also only writes back `x10`, so any syscall semantics requiring a second return register would need architecture-specific handling elsewhere. Interrupt-range labels must remain tightly aligned with actual side effects; moving code across labels can break signal/syscall restart emulation.

## Test/Build Signals
A useful build signal is successful assembly under `VGP_riscv64_linux` with no executable stack marker regressions. Runtime signals include syscall tests that force signal delivery during blocking syscalls and verify restart behavior, plus tests for successful and failing syscalls that confirm guest `x10` receives the expected result.
