# Research: sources/newlib-cygwin/winsup/cygwin/fhandler/process.cc

## Purpose

This file implements `/proc/<pid>` for Cygwin. It exposes Linux-like per-process pseudo-files and symlinks for command line, environment, executable path, root, current working directory, fd directory, uid/gid/session identifiers, maps, memory statistics, process state, mount tables, and Windows-specific process identifiers.

The implementation bridges Cygwin `pinfo` shared process state with Windows process, memory, thread, heap, and mount information. It also supports `/proc/<pid>/fd` directory listing and type detection for descriptor symlinks.

## Important APIs and Data Structures

- `process_tab[]` maps names under `/proc/<pid>` to fhandler type, virtual type, and formatter callback.
- `fhandler_process::exists()` classifies `/proc/<pid>` paths, including the special `fd` directory, trailing paths through fd symlinks, and nameless `pipe:[...]` or `socket:[...]` entries.
- `fhandler_process::fstat()` fills stat metadata based on virtual type and owning process uid/gid/start time.
- `fhandler_process::open()`, `opendir()`, `readdir()`, and `fill_filebuf()` implement table-driven virtual file access.
- `process_fd_t` passes pid path, `_pinfo`, and resolved fd virtual type into `format_process_fd`.
- `heap_info` and `thread_info` annotate `/proc/<pid>/maps` regions with Windows heap, TEB, stack, PEB, shared region, and Cygwin-specific names.
- `get_process_state(DWORD)` maps Windows thread states to Linux-like process state characters.
- `get_mem_values(...)` derives `statm`/`status` memory fields from working-set and VM counter queries.

## Control Flow

Path classification skips `/proc/<pid>` and matches the remainder against `process_tab`. A bare pid directory is `virt_rootdir`. Static entries return their table type. The `fd` directory is special: `fill_filebuf` can produce a descriptor list or resolve a single descriptor symlink. A trailing path after an fd symlink is allowed only if the descriptor target resolves to a directory.

Opening a pid directory rejects exclusive creation and writes, then marks the handle as a virtual directory. Opening a virtual file rejects writes, stores `fileid`, invokes the formatter, and positions the read pointer. Opening `fd` routes to directory behavior instead of formatting an ordinary file.

Formatter callbacks either return direct values from `_pinfo` (`ppid`, `uid`, `pgid`, `sid`, `gid`, `ctty`, `winpid`) or fetch serialized remote process data (`root`, `cwd`, `cmdline`, `environ`, `fd`). The executable formatters convert Windows program names to POSIX paths and strip `.exe` where appropriate.

The `maps` formatter opens the target process, walks virtual memory with `VirtualQueryEx`, coalesces regions with compatible permissions, resolves mapped section names, and annotates known Cygwin regions, heaps, TEBs, stacks, and PEB areas. `stat`, `status`, and `statm` query process counters, timing, scheduling/nice information, signals, and working-set classifications.

Mount formatters access the target user's shared mount table when possible, escape fields in Linux-compatible form, and emit either `mounts` or `mountinfo` syntax.

## Dependencies

- Cygwin internals: `pinfo`, `_pinfo`, process shared-memory accessors (`cmdline`, `environ`, `fds`, `fd`, `root`, `cwd`, `siginfo`), `mount_info`, `user_info`, `open_shared`, `user_shared`, `cygheap`, `path_conv`, and mount conversion helpers.
- Windows/NT APIs: `OpenProcess`, `OpenThread`, `ReadProcessMemory`, `VirtualQueryEx`, `NtQueryInformationProcess`, `NtQuerySystemInformation`, `NtQueryInformationThread`, `NtQueryVirtualMemory`, `RtlQueryProcessDebugInformation`, and debug-buffer APIs.
- Cygwin and POSIX-like helpers: `stat`, `setmntent`/`getmntent` declarations, major/minor helpers, scheduling priority conversion helpers, and signal set types.
- Shared constants and structures from Cygwin headers: PID state flags, CTTY macros, `wincap`, `SharedUserData`, `user_heap_info`, and `shared_region_info`.

## Integration Points

- `/proc` root routing in `proc.cc` delegates valid numeric pid paths to this handler.
- `/proc/<pid>/fd` integrates with both this file's directory/symlink enumeration and `process_fd.cc`, which performs reopen/stat/link operations against descriptor targets.
- `pipe.cc` and socket handlers rely on fd symlink names such as `pipe:[id]` and `socket:[id]` being classified correctly.
- `format_process_mountstuff` integrates with Cygwin user shared memory and mount tables to provide process-specific mount views.
- `get_process_state` is also used by `/proc/loadavg` in `proc.cc`.

## Risks

- Remote process inspection is inherently racy: target processes can exit while `pinfo`, handles, memory maps, fd lists, or mount data are being read.
- Access-denied cases must distinguish live inaccessible processes from zombies and missing pids to preserve Linux-like behavior.
- `/proc/<pid>/maps` relies on several Windows implementation details, including stable Cygwin shared-region addresses and PEB/TEB layout differences across Windows versions.
- `heap_info` serializes `RtlQueryProcessDebugInformation` with a named mutex because parallel calls can crash target processes; removing or narrowing that guard is risky.
- The fd trailing-path logic must avoid treating non-filesystem descriptor targets such as `pipe:[...]` as directories.
- Memory units are converted between Windows pages and Cygwin allocation granularity; mistakes would skew `status` and `statm`.

## Test and Build Signals

- Build coverage should include all NT process/thread/memory declarations and Cygwin process shared-memory helpers.
- Directory tests should validate `/proc/self` and `/proc/<pid>` entry lists, including `fd`.
- File tests should read `cmdline`, `environ`, `exe`, `exename`, `winexename`, `winpid`, `stat`, `status`, `statm`, `maps`, `mounts`, and `mountinfo`.
- Descriptor tests should check `/proc/self/fd`, individual fd symlink targets, and trailing path behavior through directory descriptors.
- Race tests should read process files while a target process exits to verify zombie and `ENOENT` paths.
- Permission tests should include another user's or restricted process where available, especially for `maps`, `cmdline`, and mount table access.
