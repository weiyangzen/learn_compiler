# Research: sources/valgrind/coregrind/vgdb-invoker-solaris.c

## Purpose
This file implements the Solaris `vgdb` invoker backend using `/proc` control files rather than `ptrace`. It creates an agent LWP inside the stopped Valgrind process to run `VG_(invoke_gdbserver)` while other threads remain stopped.

## Important APIs/Data Structures
- Implements the common invoker interface from `vgdb.h`: `invoker_invoke_gdbserver`, cleanup, restrictions, and dying notifications.
- `ctl_t` represents `/proc` control commands with either flags or register sets.
- `ctl_fd` holds `/proc/<pid>/ctl`; closing it with `PR_RLC` resumes the inferior.
- `write_memory` writes into `/proc/<pid>/as`.
- `attach` opens the control file, sets `PR_RLC`, issues `PCSTOP`, and validates stopped state through `/proc/<pid>/status`.
- `get_regs` reads the first LWP's register set from `/proc/<pid>/lwp/1/lwpstatus`.
- `setup_stack_frame` mutates registers and stack memory for x86/amd64 32-bit or 64-bit target modes.
- `invoke_agent` sends `PCAGENT`, discovers `/proc/<pid>/lwp/agent`, and resumes the agent with `PCRUN`.
- `wait_for_agent_exit` waits on the agent control file with `PCWSTOP` or observes that it disappeared.

## Control Flow
`invoker_invoke_gdbserver` attaches and stops the process, reads the first thread's registers, prepares an ABI-correct call frame for `shared32/64->invoke_gdbserver`, creates a stopped agent thread with those registers, resumes the agent, waits until it exits through the gdbserver handoff path, and detaches by closing the control file. Cleanup also detaches by closing the control file.

## Dependencies
The file includes `vgdb.h` and uses Solaris `/proc` types and constants such as `pstatus_t`, `lwpstatus_t`, `prgregset_t`, `PCSET`, `PCSTOP`, `PCAGENT`, `PCRUN`, `PCWSTOP`, `PR_RLC`, and register indexes such as `REG_RSP`, `REG_RIP`, and `UESP`. It relies on shared vgdb metadata for the 32-bit/64-bit `invoke_gdbserver` address.

## Integration Points
`vgdb.c` invokes this backend when it needs to wake a Solaris Valgrind process. It integrates with Solaris process control, the embedded gdbserver's `invoke_gdbserver`/agent exit protocol, and the same shared-memory handshake used by other invokers.

## Risks
The backend has little recovery if agent creation or resume partially succeeds, as the comments note there may be no external way to remove the agent. Register setup is only implemented for x86/amd64 paths. `/proc` file semantics and LWP numbering assumptions are critical, especially reading `/lwp/1` and `/lwp/agent`.

## Test/Build Signals
Solaris builds validate `/proc` constants and register indexes. Runtime signals include vgdb attach to blocked processes, agent creation/resume/exit, command relay while all normal threads are stopped, and cleanup behavior after detach or connection loss.
