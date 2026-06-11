# Research: sources/systemtap/runtime/syscall.h

Source group: `group-007659-c4991542184f`
Grouped report: `Docs/researches/groups/group-007659-c4991542184f_research.md`

## `sources/systemtap/runtime/syscall.h`
- Purpose: architecture- and ABI-specific syscall-number and argument extraction helpers for probes around syscalls.
- Important symbols/config:
  - Per-arch syscall number macros for `mmap`, `mmap2`, `mprotect`, `munmap`, `mremap`; many are task-dependent for compat ABIs.
  - `_stp_syscall_get_nr()` specializations for x86, powerpc, mips, ia64, s390, arm, aarch64.
  - `_stp_syscall_get_arguments()` implementations per architecture and fallback to `asm/syscall.h` helpers when available.
  - Return-value helpers such as `syscall_get_return_value()` for several arches.
  - Many feature gates: `STAPCONF_ASM_SYSCALL_H`, `STAPCONF_SYSCALL_GET_ARGS_3ARGS`, `CONFIG_IA32_EMULATION`, `CONFIG_COMPAT`, etc.
- Dependencies: kernel register layouts (`struct pt_regs`), thread flags, compat-task helpers, optional unwind code on ia64.
- Integration role: normalizes syscall inspection for higher-level runtime code that cannot hardcode per-arch register layouts.
- Risks:
  - Very architecture-specific and easy to bit-rot; some comments explicitly note broken kernel helpers or disabled sign-extension logic.
  - Mixed compat/native ABI handling is subtle, especially on x86_64, MIPS, s390, and ia64.
- Study notes: the most valuable parts are the task-dependent compat branches; they explain why raw `pt_regs` access is not uniform.
