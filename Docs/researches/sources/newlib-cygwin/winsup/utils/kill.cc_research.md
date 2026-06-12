# Research: sources/newlib-cygwin/winsup/utils/kill.cc

## Purpose

`kill.cc` implements Cygwin's `kill` utility. It sends POSIX signals to Cygwin processes, lists signal names, translates signal names and numbers, and can force termination through Win32 process APIs when normal signaling fails or when Windows PIDs are requested.

## Important APIs and Data Structures

Option parsing is defined by `longopts[]` and `opts`. Signal translation uses Cygwin-provided `sys_sigabbrev`, `strtosigno`, `SIGRTMIN`, `SIGRTMAX`, and `NSIG`. `getsig`, `strtortsig`, and `strsigno` handle regular and realtime signal spellings.

Forced termination uses `cygwin_internal(CW_GETPINFO_FULL)` to translate Cygwin PIDs to Win32 PIDs, `cygwin_internal(CW_WINPID_TO_CYGWIN_PID)` for `--winpid`, and Win32 APIs `OpenProcessToken`, `LookupPrivilegeValue`, `AdjustTokenPrivileges`, `OpenProcess`, `WaitForSingleObject`, and `TerminateProcess`.

## Control Flow

`main` parses signal-selection options (`-s`, `-SIGNAL`), list/table modes, `--force`, and `--winpid`. List and table modes exit immediately. After validating the selected signal, it parses each PID as a signed integer, optionally converts Windows PID input to a Cygwin PID, and calls `kill`.

If `kill` succeeds and `--force` is set, `forcekill` is called in wait mode to ensure the process exits. If `kill` fails and `--force` is set, `forcekill` tries direct Win32 termination. Otherwise the utility reports the `kill` error and returns failure.

## Dependencies

The file depends on POSIX signal APIs, Cygwin internal process information, Cygwin signal-name helpers, and Windows privilege/process APIs. Version output uses `<cygwin/version.h>`.

## Integration Points

Normal operation integrates with Cygwin's signal delivery semantics. `--force` crosses into native Windows termination and uses the signal number shifted into the process exit code. `--winpid` is explicitly a bridge for callers that know native PIDs.

## Risks

Forced termination is destructive and bypasses normal signal handling. Realtime signal parsing accepts several symbolic forms, so validation must be kept aligned with Cygwin's realtime range. The `-SIGNAL` parsing path shares syntax space with negative PIDs and contains special handling to avoid misinterpreting a negative PID after a signal has already been selected.

## Test and Build Signals

Build validation requires Cygwin signal helpers and `cygwin_internal` constants. Behavioral tests should cover `-l`, `-l SIGNAL`, `-L`, numeric signals, `SIG` prefixes, realtime signal spellings, negative PID handling, invalid PIDs, normal signal delivery, `--force`, and `--winpid` translation.
