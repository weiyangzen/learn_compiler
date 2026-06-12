# Research: sources/newlib-cygwin/winsup/cygwin/fhandler/process_fd.cc

## Purpose

This file implements operations on `/proc/<pid>/fd/<desc>` targets that need to act on the underlying file handler rather than only the virtual symlink text. It supports reopening a descriptor, following fd symlinks for `fstat`, and creating hard links through `linkat`-style behavior.

It is intentionally narrow: directory listing and symlink formatting are in `process.cc`; this file fetches a real or reconstructed `fhandler_base` for a single descriptor target.

## Important APIs and Data Structures

- `fhandler_process_fd::fetch_fh(HANDLE &out_hdl, uint32_t flags)` is the core helper. It parses pid and fd from `get_name()`, duplicates the underlying Windows handle into the current process, reconstructs a `path_conv`, and builds a matching fhandler.
- `fhandler_process_fd::fd_reopen(int flags, mode_t mode)` fetches the target fhandler and calls `open_with_arch`.
- `fhandler_process_fd::fstat(struct stat *)` delegates to `fhandler_process::fstat` unless fd symlinks should be followed, then calls the target handler's `fstat`.
- `fhandler_process_fd::link(const char *newpath)` fetches the target handler with `FFH_LINKAT` and delegates `link`.
- `FFH_LINKAT` prevents linking anonymous `O_TMPFILE | O_EXCL` descriptors.

## Control Flow

`fetch_fh` parses `/proc/<pid>/fd/<fd>` after the common `/proc/` prefix. For the current process, it uses `cygheap_fdget` to access the live descriptor, copies the descriptor `path_conv`, and uses the current process pseudo-handle. For a remote process, it validates `pinfo`, opens the process with `PROCESS_DUP_HANDLE`, retrieves serialized path conversion data with `p->file_pathconv`, and deserializes it.

Once it has a source handle, `fetch_fh` duplicates it into the current process with `DUPLICATE_SAME_ACCESS`. If the serialized POSIX path is relative, which happens for special targets like pipes and sockets, it prefixes the current `/proc/<pid>/fd/` path so the fhandler can be built against a usable pseudo-path. It then calls `build_fh_pc(pc)` and returns the new handler plus duplicated handle.

`fd_reopen`, `fstat`, and `link` all follow the same lifecycle: fetch handler and handle, attach the handle, perform the target operation, close the duplicated handle, and delete the temporary fhandler.

## Dependencies

- Cygwin descriptor and process state: `cygheap_fdget`, `pinfo`, `_pinfo::file_pathconv`, `path_conv::deserialize`, and descriptor flags.
- Fhandler construction and delegation: `build_fh_pc`, `fhandler_base::open_with_arch`, `fhandler_base::fstat`, and `fhandler_base::link`.
- Windows handle duplication: `OpenProcess(PROCESS_DUP_HANDLE)`, `DuplicateHandle`, `GetCurrentProcess`, and `CloseHandle`.
- Shared proc path constants from `proc.cc`, especially `proc_len`.

## Integration Points

- `process.cc` identifies `/proc/<pid>/fd/<desc>` paths as `FH_PROCESSFD`; this file supplies the operations that need real target behavior.
- Pipe and socket pseudo-targets depend on the relative-path prefixing logic to become reopenable through their own fhandlers.
- `linkat` semantics depend on the `FFH_LINKAT` flag and the target fhandler's own `link` implementation.
- `fstat` behavior depends on `pc.follow_fd_symlink()`: when false, the virtual symlink itself is statted by the parent process handler.

## Risks

- Parsing assumes the path shape produced by proc routing. Malformed names can lead to incorrect fd parsing if upstream classification changes.
- Remote descriptor operations are racy: the target process can close or replace the fd between serialization and handle duplication.
- Handle lifetime must be exact. Each duplicated handle is closed after use, and temporary fhandlers are deleted.
- Relative pseudo-path reconstruction is required for non-filesystem descriptors; mistakes can break pipe/socket reopening or stat behavior.
- `FFH_LINKAT` must reject anonymous temporary files, otherwise link semantics could expose files that should remain unnamed.

## Test and Build Signals

- Build coverage should include process fd declarations, `path_conv` serialization APIs, and fhandler factory functions.
- Tests should reopen `/proc/self/fd/<n>` for regular files, directories, pipes, and sockets where supported.
- `fstat` tests should compare following and not following fd symlinks.
- Link tests should cover successful hard-link creation through a normal fd and rejection for anonymous `O_TMPFILE | O_EXCL` descriptors.
- Remote-process tests should duplicate descriptors from a child process and handle child exit races gracefully.
