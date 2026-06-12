# Research: sources/newlib-cygwin/libgloss/rs6000/sol-syscall.S

## Purpose
Solaris syscall assembly wrappers for an RS/6000/PowerPC hosted libgloss configuration.

## Important APIs/Data Structures
Defines Solaris syscall numbers such as `SYS_syscall`, `SYS_exit`, `SYS_fork`, `SYS_read`, `SYS_write`, `SYS_open`, `SYS_close`, `SYS_wait`, `SYS_creat`, `SYS_link`, `SYS_unlink`, `SYS_exec`, `SYS_chdir`, `SYS_time` and exports wrapper entry points such as `_exit`, `name`.

## Control Flow
Each wrapper loads a Solaris syscall number, performs the PowerPC system-call instruction sequence, returns on success, or branches to `_cerror` for errno handling.

## Dependencies
Depends on `ppc-asm.h`, Solaris PowerPC syscall ABI details, and `_cerror` from `sol-cfuncs.c`.

## Integration Points
Paired with `sol-cfuncs.c` for the Solaris BSP path, though that path is commented out in the visible makefile.

## Risks
Disabled/stale support and syscall-number drift are the main risks.

## Test/Build Signals
Re-enabling the Solaris BSP and running file/time/process syscall smoke tests would validate it.
