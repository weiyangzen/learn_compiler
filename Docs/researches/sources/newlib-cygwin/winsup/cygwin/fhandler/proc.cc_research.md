# Research: sources/newlib-cygwin/winsup/cygwin/fhandler/proc.cc

## Purpose

This file implements the root `/proc` virtual filesystem handler for Cygwin. It exposes Linux-like process and system pseudo-files backed by Cygwin state, Windows NT system information, registry data, mount tables, CPU feature discovery, locale enumeration, and device metadata.

It also routes path resolution under `/proc` to more specialized handlers such as `/proc/<pid>`, `/proc/<pid>/fd`, `/proc/net`, `/proc/sys`, `/proc/sysvipc`, and registry handlers.

## Important APIs and Data Structures

- `proc_tab[]` is the central virtual file table for root `/proc` entries. It maps names to fhandler types, virtual file types, and optional formatter callbacks.
- `proc` and `proc_len` define the canonical `/proc` prefix shared by several fhandlers.
- `virt_tab_search()` performs binary lookup in a sorted `virt_tab_t` table and is reused by other proc-family handlers.
- `fhandler_proc::get_proc_fhandler(const char *)` resolves a pathname to `FH_PROC`, `FH_PROCESS`, `FH_PROCESSFD`, `FH_PROCNET`, `FH_PROCSYS`, `FH_PROCSYSVIPC`, registry handlers, or `FH_NADA`.
- `fhandler_proc::exists()`, `fstat()`, `opendir()`, `readdir()`, `open()`, and `fill_filebuf()` implement the virtual filesystem behavior.
- Formatter callbacks produce pseudo-file contents: `format_proc_loadavg`, `meminfo`, `stat`, `version`, `uptime`, `cpuinfo`, `partitions`, `self`, `cygdrive`, `mounts`, `filesystems`, `swaps`, `devices`, `misc`, `locales`, and `codesets`.

## Control Flow

Path resolution removes the `/proc` prefix, collapses leading separators, and first checks static entries in `proc_tab`. If no static entry matches, it parses a leading numeric pid and validates it through `pinfo`. Valid pid roots route to `FH_PROCESS`; valid pid `fd/<entry>` paths route to `FH_PROCESSFD`. Nonexistent pid subdirectories return `FH_NADA`, while bare nonexistent pid names remain `FH_PROC` so creation attempts can report read-only filesystem errors.

Directory operations combine static `/proc` entries with live Cygwin process ids. `opendir` allocates a `winpids` snapshot in `DIR->__handle`; `readdir` emits `proc_tab` entries first, then numeric process directories from that snapshot.

Opening `/proc` itself sets `diropen`. Opening static entries rejects writes and creation, resolves the table index into `fileid`, invokes the formatter into `filebuf`, and sets binary read flags and the initial position. Non-`FH_PROC` entries are treated as directories or delegated to their own fhandler during path conversion.

Formatting functions mostly allocate or resize `destbuf`, query runtime state, and return byte length. They provide Linux-shaped text for system status, CPU topology/features, partitions, swaps, devices, locales, and codesets.

## Dependencies

- Cygwin virtual filesystem infrastructure: `fhandler_virtual`, `virt_tab_t`, `virtual_ftype_t`, `virt_ftype_to_dtype`, `path_conv`, `winpids`, `pinfo`, `mount_table`, `fs_names`, and device major/minor helpers.
- Windows/NT system APIs: `NtQuerySystemInformation`, `NtOpenDirectoryObject`, `NtQueryDirectoryObject`, `NtOpenFile`, `DeviceIoControl`, registry query helpers, `EnumSystemLocalesEx`, `GetLocaleInfoEx`, volume mount APIs, and group affinity APIs.
- CPU discovery helpers: `cpuid`, cache helper functions, Windows processor registry keys, and Cygwin `wincap`.
- System APIs exposed through Cygwin: `sysinfo`, `getloadavg`, `uname_x`, `cygwin_conv_path`, and locale charset helpers.

## Integration Points

- This file is the entry point for routing `/proc` paths to the other fhandlers in this work item: process, process fd, net, sys, and sysvipc.
- `/proc/self`, `/proc/cygdrive`, and `/proc/mounts` are symlink-like virtual entries produced by formatter functions.
- `/proc/loadavg` calls `get_process_state`, which is implemented in `process.cc`, linking root `/proc` process summaries to per-process state code.
- Mount and filesystem pseudo-files integrate with Cygwin mount tables and filesystem name tables.
- Device and partition pseudo-files integrate with Cygwin device numbering and Windows `\Device` enumeration.

## Risks

- `proc_tab` must remain sorted for `virt_tab_search`; adding entries out of order would break binary lookup.
- `format_proc_cpuinfo` is long and architecture-sensitive. It changes thread group affinity while probing per-CPU data and must restore affinity correctly.
- NT system information structure sizes and comments indicate version-specific uncertainty, especially for performance information.
- Formatter output is Linux-compatible but approximate in places, such as swap-in statistics and load/process state mapping.
- Large formatter buffers are often built in temporary buffers and copied to `destbuf`; allocation size mistakes can corrupt pseudo-file output.
- Path classification affects errno behavior for creation, writes, missing pids, and delegated subtrees.

## Test and Build Signals

- Build signals include successful compilation with proc fhandler declarations, NT structures, CPU helper functions, locale APIs, and device constants.
- Directory tests should verify `/proc` contains static entries plus numeric Cygwin process directories.
- Path routing tests should cover `/proc/self`, `/proc/<pid>`, `/proc/<pid>/fd`, `/proc/net`, `/proc/sys`, `/proc/sysvipc`, and unknown entries with and without `O_CREAT`.
- Pseudo-file tests should read representative files such as `version`, `uptime`, `stat`, `meminfo`, `filesystems`, `swaps`, `devices`, `misc`, `locales`, and `codesets`.
- Hardware-dependent files such as `cpuinfo` and `partitions` need tolerant tests that validate structure and non-crashing behavior rather than exact values.
