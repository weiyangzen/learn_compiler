# Research: sources/valgrind/coregrind/m_syswrap/syswrap-main.c

## Purpose

This file is Valgrind coregrind's central syscall driver. It converts guest CPU syscall state into a canonical `SyscallArgs` record, dispatches to OS/architecture wrapper tables, optionally runs the real kernel syscall, writes a canonical `SyscallStatus` back into guest state, runs post handlers, and handles interrupted/restarted blocking syscalls. It is deliberately architecture-heavy: the file contains register and stack argument mappings for many guest ABIs, including MIPS32, MIPS64, and nanoMIPS Linux.

## Important APIs and Data Structures

- `VG_(client_syscall)(ThreadId tid, UInt trc)` is the main entry point called by the scheduler when guest execution reaches a syscall trap.
- `VG_(post_syscall)(ThreadId tid)` completes post-wrapper processing and tool callbacks after the result is in guest state.
- `VG_(fixup_guest_state_after_syscall_interrupted)(...)` repairs guest state when a blocking syscall is interrupted by an async signal.
- `ML_(fixup_guest_state_to_restart_syscall)(ThreadArchState* arch)` backs the guest PC/IP over the syscall instruction so the guest can retry.
- `SyscallArgs` stores the canonical syscall number plus up to eight canonical arguments. On FreeBSD/Darwin it also tracks original syscall numbers.
- `SyscallStatus` stores whether a syscall is idle, handed to the kernel, or complete, plus the canonical `SysRes`.
- `SyscallArgLayout` describes where each syscall argument lives in guest registers or on the guest stack so wrapper macros can mark register reads correctly.
- `SyscallInfo` is a per-thread record containing original args, modified args, status, and flags such as `SfMayBlock`, `SfPostOnFail`, `SfPollAfter`, `SfKernelRestart`, and `SfNoWriteResult`.
- `get_syscall_entry()` selects the target OS wrapper table, calling `ML_(get_linux_syscall_entry)` for Linux.

## Control Flow

`VG_(client_syscall)` first initializes per-thread `syscallInfo`, validates the thread, and on Linux may extend the root thread stack to match kernel grow-down behavior. It reads guest registers/stack through `getSyscallArgsFromGuestState`, copies the original args, initializes status to `SsHandToKernel`, finds a `SyscallTableEntry`, computes `SyscallArgLayout`, calls tool pre-syscall hooks, and invokes the wrapper's `before` callback.

After the pre-wrapper returns, control splits by status. If the wrapper completed with success or failure, this file validates allowed flags and keeps the syscall out of the kernel. If status remains `SsHandToKernel`, nonblocking calls use `VG_(do_syscall)` directly with canonical args, while possibly blocking calls flush modified args into guest state, release the Big Lock, invoke the platform assembly `ML_(do_syscall_for_client_WRK)`, reacquire the lock, and re-read the result from guest state.

The completed result is written to guest state unless `SfNoWriteResult` is set, gdbserver is notified, and `VG_(post_syscall)` runs. Post handling validates that the tracked `SyscallStatus` matches the current guest state, invokes the wrapper's `after` callback on success or allowed failure, rewrites any modified post result, calls tool post-syscall hooks, clears the syscall status, and performs requested signal polling or yielding.

Interrupted blocking syscalls are fixed up by comparing the real IP against assembly labels such as `ML_(blksys_setup)`, `ML_(blksys_restart)`, `ML_(blksys_complete)`, `ML_(blksys_committed)`, and `ML_(blksys_finished)`. Depending on where the interrupt landed, the code restarts the guest syscall, returns `EINTR`, commits a supplied `SysRes`, or treats an already committed result as complete and runs post handling.

## Dependencies

This file depends on core Valgrind modules for address space management, thread state, signal handling, scheduler locking, VEX guest-state offsets, syscall wrappers, gdbserver reporting, and tool callbacks. The actual kernel handoff is in platform assembly exposed as `ML_(do_syscall_for_client_WRK)` or OS-specific variants. OS-specific syscall tables are externalized through `ML_(get_linux_syscall_entry)`, `ML_(get_freebsd_syscall_entry)`, `ML_(get_darwin_syscall_entry)`, and `ML_(get_solaris_syscall_entry)`.

For the listed MIPS files, the relevant compile-time branches are `VGP_mips32_linux`, `VGP_mips64_linux`, and `VGP_nanomips_linux`. They use `VexGuestMIPS32State` or `VexGuestMIPS64State`, MIPS register offsets such as `OFFSET_mips32_r2` and `OFFSET_mips64_r2`, and MIPS-specific `VG_(mk_SysRes_*)` constructors.

## Integration Points

The architecture-specific MIPS wrapper files integrate here by providing `ML_(get_linux_syscall_entry)`, wrapper callbacks generated with `DEFN_PRE_TEMPLATE`/`DEFN_POST_TEMPLATE`, clone helper assembly names referenced by generic Linux clone handling, and platform-specific syscall tables.

MIPS32 canonicalization reads syscall number from `r2`/`v0`, arguments from `r4`-`r7` and stack slots at `sp+16`, `sp+20`, `sp+24`, with a special `__NR_syscall` path that shifts arguments and marks `arg8`. MIPS64 reads syscall number from `r2` and arguments from `r4`-`r11`. nanoMIPS uses the MIPS32 VEX state but treats `r2` as the syscall register and `r4`-`r11` as register arguments.

MIPS status writeback is ABI-sensitive. MIPS32/MIPS64 set `r2`/`v0`, `r3`/`v1`, and `r7`/`a3` for result/error signaling. nanoMIPS reads and writes only `r4`/`a0` through `VG_(mk_SysRes_nanomips_linux)` and `OFFSET_mips32_r4`, matching its syscall return convention. Restart handling backs MIPS32/MIPS64 `guest_PC` over a 4-byte `syscall` encoding, while nanoMIPS backs over a 16-bit or 32-bit `syscall[32]`-style encoding by inspecting halfwords.

## Risks

- The register/stack mapping code is a high-risk ABI boundary. A mismatch with the per-architecture wrapper tables silently corrupts syscall arguments or results.
- MIPS32 uses raw guest stack reads and writes for args beyond `a3`; shallow, unmapped, or invalid guest stacks would be sensitive here.
- `__NR_syscall` shifting on MIPS32 is encoded using `arg8` as an internal marker. Any wrapper that treats `arg8` as a real syscall argument on MIPS32 would be wrong.
- `SfNoWriteResult` must be used carefully. The main driver assumes status and guest state normally agree, and skips that invariant only when the flag is present.
- Restart logic depends on exact instruction bytes and assembly label ranges. nanoMIPS variable-length syscall encodings make this especially delicate.
- The blocking path releases the Big Lock while the assembly helper mutates guest state, so only thread-local state should be touched during that window.

## Test and Build Signals

The file is guarded by many `#if defined(VGP_*)` branches; compile coverage requires building the relevant Valgrind targets, especially MIPS32, MIPS64, and nanoMIPS Linux for this subset. Useful runtime signals include syscall tracing (`VG_(clo_trace_syscalls)`), signal tracing (`VG_(clo_trace_signals)`), gdbserver syscall reports, wrapper assertion failures in status equality checks, and missing-wrapper warnings from `bad_before`.

Focused validation should include MIPS argument-heavy syscalls, blocking syscalls interrupted by signals, `sigreturn`/`rt_sigreturn`, `pipe` dual-result behavior, `mmap` address-space notifications, and syscall restart paths. Build failures are likely to appear as missing VEX offsets, wrong `SysRes` constructor names, or unresolved architecture-specific `ML_` symbols.
