# Research: sources/valgrind/coregrind/vgdb-invoker-freebsd.c

## Purpose
This file implements the FreeBSD `vgdb` invoker backend. It forces a blocked Valgrind process to run its embedded gdbserver by attaching with FreeBSD `ptrace`, modifying the stopped process registers/stack to call `invoke_gdbserver`, continuing execution, then restoring state and detaching.

## Important APIs/Data Structures
- Implements the `vgdb.h` invoker interface: `invoker_invoke_gdbserver`, `invoker_cleanup_restore_and_detach`, `invoker_restrictions_msg`, and `invoker_valgrind_dying`.
- `pid_of_save_regs`, `pid_of_save_regs_continued`, `signal_queue_sz`, `signal_queue`, and `dying` track cleanup and deferred-signal handling.
- `ptrace_write_memory` writes possibly unaligned bytes through `PT_READ_I`/`PT_WRITE_I`.
- `waitstopped`, `stop`, `attach`, and `detach_from_all_threads` manage process stop/attach/detach state.
- `reg_save`, `getregs`, and `setregs` preserve and modify `struct reg`.

## Control Flow
`invoker_invoke_gdbserver` attaches to the main pid, gets registers, saves them, computes the stack pointer for the target architecture, writes/passes a check argument and bad return address as required by ABI, points the instruction pointer at `shared32/64->invoke_gdbserver`, sets registers, continues the process, waits for the SIGSTOP emitted when gdbserver returns control, restores registers, replays queued signals, and detaches. Cleanup hooks call restore/detach unless the Valgrind process is already dying.

## Dependencies
The file includes `config.h`, `vgdb.h`, and `pub_core_threadstate.h`, plus FreeBSD/system headers for `ptrace`, registers, signals, wait status, uio, ELF, and procfs. It depends on `shared32`/`shared64` metadata from `vgdb.c` to find the target function address and word-size mode.

## Integration Points
`vgdb.c` calls this backend from its invoker thread when FIFO/shared-memory counters show Valgrind is not consuming commands. It integrates with the embedded gdbserver's `invoke_gdbserver` and `give_control_back_to_vgdb` protocol, and with FreeBSD process-level ptrace semantics.

## Risks
FreeBSD ptrace works at process level, so attach behavior differs from Linux LWP-level handling and can interrupt blocking syscalls such as `select`. Architecture register setup is hand-coded for x86, amd64, and arm64, with unsupported combinations failing by assertion or `XERROR`. Signals received while registers are redirected are queued with a fixed practical limit, and cleanup must run to avoid leaving the inferior stopped or with modified registers.

## Test/Build Signals
FreeBSD architecture builds validate register-field names and supported macro branches. Runtime signals include vgdb gdbserver tests, attach/detach cleanup after interrupted sessions, command delivery while Valgrind is blocked, queued-signal replay, and known differing behavior in tests such as `gdbserver_tests/nlcontrolc`.
