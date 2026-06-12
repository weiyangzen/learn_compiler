# Research: sources/newlib-cygwin/winsup/utils/ps.cc

## Purpose

`ps.cc` implements Cygwin's process status utility. It lists Cygwin processes by default, can include all users, filter by PID or UID, print summary/full/long formats, and optionally include non-Cygwin Windows processes with `-W`.

## Important APIs and Data Structures

- CLI options are defined by `longopts` and `opts`.
- `external_pinfo` records are fetched with `cygwin_internal(CW_GETPINFO...)`.
- `start_time()`, `to_time_t()`, and `ttynam()` format process time and TTY fields.
- `ucbuf` wraps `SYSTEM_PROCESS_ID_INFORMATION` plus a wide path buffer for Windows process image queries.
- `output_buffer` bounds each rendered row before width trimming by `ps_print()`.

## Control Flow

`main()` initializes defaults to long format for the current UID, parses flags, locks the Cygwin process table, and optionally enables debug privilege plus a drive map for `-W`. It determines output width from `COLUMNS` or terminal size, prints the selected header, iterates process records with `CW_NEXTPID`, applies PID/user filters, formats process status and names, optionally retrieves Windows image names and creation times, and prints each row.

## Dependencies

The utility depends on Cygwin process table internals, `external_pinfo` version compatibility, Cygwin drive-map helpers, passwd lookup, terminal ioctl sizing, NT system information queries, and Win32 process timing APIs.

## Integration Points

`ps` is a primary consumer of Cygwin's pinfo interface. It bridges Cygwin PIDs, Windows PIDs, POSIX UID names, native NT image paths, and terminal formatting conventions.

## Risks

Process state can change while being queried, especially when mixing Cygwin and Windows-only processes. `-W` requires debug privilege for full coverage and falls back to boot time when creation time is inaccessible. Command-line allocation for `-f` depends on Cygwin internals and can fail, falling back to process name.

## Test and Build Signals

Build signals include availability of Cygwin private pinfo definitions and NT headers. Runtime signals include stable output for default, `-f`, `-s`, `-p`, `-u`, and `-W`; exit status 1 when a requested PID is absent; and correct width clipping without corrupting rows.
