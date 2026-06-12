# Research: sources/newlib-cygwin/winsup/cygwin/path.cc

## Purpose

`path.cc` is Cygwin's central path translation and current-directory implementation. It converts between POSIX, Win32, and NT native paths; resolves mounts, devices, virtual filesystems, suffixes, and symlinks; creates and reads multiple symlink formats; exposes public path conversion APIs; implements cwd synchronization with the Windows process environment block; and provides basename/dirname helpers.

## Important APIs and Data Structures

- `path_prefix_p`, `pathnmatch`, `pathmatch`, and `has_dot_last_component` provide path comparison and special-component helpers.
- `normalize_posix_path` and `normalize_win32_path` canonicalize user input while preserving Cygwin semantics for `//`, drive paths, UNC paths, dot components, relative paths, and parent traversal.
- `path_conv::check` is the main resolver. It normalizes input, translates through `mount_table`, handles devices and virtual paths, searches suffixes, probes symlinks, follows symlink chains, gathers filesystem information, sets `path`, `posix_path`, `dev`, `fileattr`, `mount_flags`, `path_flags`, `caseinsensitive`, and optional open handles.
- `symlink_info` records symlink probe state: contents, suffix state, path/mount flags, file attributes, device information, mode, and error state. Its methods inspect shortcut, sysfile, reparse-point, NFS, and virtual symlink targets.
- `suffix_scan` drives suffix probing for configured executable suffixes and `.lnk` shortcuts.
- Symlink creation functions include public `symlink`, `symlink_worker`, and format-specific helpers `symlink_nfs`, `symlink_native`, and `symlink_wsl`.
- Symlink reading/probing functions include `readlink`, `symlink_info::check_shortcut`, `check_sysfile`, `check_reparse_point`, `check_nfs_symlink`, `posixify`, and `check_reparse_point_target`.
- Path conversion exports include `cygwin_conv_path`, `cygwin_create_path`, `realpath`, `canonicalize_file_name`, `cygwin_posix_path_list_p`, `env_PATH_to_posix`, `cygwin_conv_path_list`, and `cygwin_split_path`.
- Current-directory state is managed by `cwdstuff`, `fcwd_access_t`, and architecture-specific `find_fast_cwd_pointer_*` helpers.
- Utility exports include `getcwd`, `getwd`, `get_current_dir_name`, `chdir`, `fchdir`, `basename`, `__gnu_basename`, and `dirname`.

## Control Flow

`path_conv::check` is the core control flow. It clears prior state, normalizes the input path, notes trailing directory requirements, and repeatedly scans from the full path toward parent components. For each candidate it asks the mount table to convert POSIX to Win32, handles special devices and virtual filesystems, and calls `symlink_info::check` for real filesystem paths. If a symlink is found and should be followed, it splices the symlink contents with any remaining tail, enforces `SYMLOOP_MAX`, and restarts resolution. If a real object is found, it records suffix, attributes, filesystem properties, ACL behavior, inode reliability, case sensitivity, executable uncertainty, and POSIX path storage.

`normalize_posix_path` resolves relative paths against `cygheap->cwd`, strips duplicate slashes, handles `.` and `..`, and validates parents before removing `..` when POSIX semantics require existing path components. If Windows syntax is detected, it delegates to `normalize_win32_path` and converts backslashes to slashes for internal POSIX-style handling. `normalize_win32_path` handles long-path prefixes, `\\?\UNC`, device paths, drive-current-directory behavior, duplicate separators, and `..` without crossing drive/UNC roots.

Symlink creation begins in `symlink`, which validates inputs and resolves the new path without following the final component. `symlink_worker` chooses a symlink storage format from `allow_winsymlinks`, filesystem capabilities, and special cases: NFS EA symlinks, native Windows symlinks, WSL/LX reparse points, Windows `.lnk` shortcuts, or Cygwin SYSTEM-cookie files. It then creates or overwrites the underlying object with NT APIs, writes the selected payload, sets attributes, and applies created-file access where ACLs are supported.

Symlink probing in `symlink_info::check` opens the candidate with `FILE_OPEN_REPARSE_POINT`, updates filesystem info, obtains attributes, and distinguishes native reparse points, shortcuts, sysfile symlinks, NFS links/FIFOs, sockets, devices, normal files, and inaccessible existing objects. When following native symlinks or virtual drives, it compares `GetFinalPathNameByHandleW` with the requested NT path; a different final path is returned as negative symlink length to make `path_conv::check` restart on the resolved path.

Public conversion APIs wrap `path_conv` and `mount_table`. `cygwin_conv_path` converts POSIX to Win32 ANSI/wide or Win32 ANSI/wide to POSIX, optionally returning required buffer size. `realpath` converts Win32-like inputs to POSIX first, then resolves through `path_conv`. Path-list conversion splits on `;` or `:`, handles quoted Windows environment path entries, and converts each element.

`cwdstuff::set` opens the target directory with NT APIs, preserves POSIX semantics where Windows `SetCurrentDirectory` is insufficient, stores both Win32 and POSIX cwd forms, records errors that affect native process startup, and calls `override_win32_cwd`. `override_win32_cwd` updates the PEB current directory and FAST_CWD structure either through a discovered fast-cwd pointer or a guarded fallback around `RtlSetCurrentDirectory_U`.

## Dependencies

- Windows and NT APIs: `NtCreateFile`, `NtOpenFile`, `NtQueryInformationFile`, `NtQueryAttributesFile`, `NtQueryDirectoryFile`, `NtFsControlFile`, `NtSetInformationFile`, `NtWriteFile`, `Rtl*` Unicode/path helpers, `GetFinalPathNameByHandleW`, `CreateSymbolicLinkW`, `QueryDosDeviceW`, `SHGetDesktopFolder`, PEB/TEB access, and file reparse structures.
- Cygwin global state and helpers: `cygheap`, `cygwin_shared`, `user_shared`, `mount_table`, `tmp_pathbuf`, `fs_info`, `path_conv_handle`, `fhandler_virtual`, `build_fh_dev`, device identifiers, mount flags, path flags, and errno/debug helpers.
- Filesystem and symlink constants: `SYMLINK_MAX`, `NT_MAX_PATH`, `stat_suffixes`, `SYMLINK_COOKIE`, `SOCKET_COOKIE`, NFS EA names, WSL/LX reparse tags, Cygwin socket GUIDs, and Windows file attributes.
- Security/ACL integration for created symlinks through `set_created_file_access`.
- Architecture-specific FAST_CWD discovery functions for x86_64 and aarch64.

## Integration Points

- Nearly every path-taking syscall and file handler depends on `path_conv` results for native path, POSIX path, device type, file attributes, symlink status, mount behavior, case sensitivity, and optional handles.
- `ntea.cc` and other file APIs reuse `stat_suffixes`, `path_conv`, and filesystem classification.
- `nlsfuncs.cc` calls `cwdstuff::reset_posix` when locale changes require cwd re-encoding.
- Process spawning uses cwd error state to decide whether a native Windows child can inherit the current directory.
- Public Cygwin APIs exported through `cygwin.din` use this file's conversion and path-list routines.
- Shell/user tools observe behavior through `symlink`, `readlink`, `realpath`, `getcwd`, `chdir`, basename/dirname, and path-list conversion.

## Risks

- `path_conv::check` is high complexity and mixes normalization, mount translation, device handling, virtual filesystem behavior, symlink following, suffix probing, handle retention, and filesystem metadata. Small changes can affect many syscalls.
- Symlink behavior depends on filesystem capabilities, Windows policy, privilege, remote/local status, and `allow_winsymlinks`; fallback order changes are user-visible.
- Native reparse points, WSL symlinks, junctions, app execution aliases, Cygwin sockets, NFS links, and shortcut files all share probe paths but require different error and flag handling.
- Manual buffer management around `NT_MAX_PATH`, `MAX_PATH`, reparse buffers, and temporary path buffers risks truncation, overflow, or `ELOOP`/`ENAMETOOLONG` edge cases.
- Case sensitivity and DOS filename mangling depend on mount flags, global object-case behavior, filesystem probing, and incoming path syntax.
- Current-directory synchronization with FAST_CWD and the PEB is Windows-version- and architecture-sensitive; mistakes can leak handles, race with Win32 APIs, or break native child process behavior.
- `realpath`, path-list conversion, basename, and dirname intentionally carry compatibility quirks; simplifying them can break ABI or glibc/POSIX compatibility.

## Test/Build Signals

- Build should resolve all NT structures, reparse tags, shell COM interfaces, device constants, FAST_CWD architecture hooks, and Cygwin path/mount declarations.
- Path tests should cover POSIX, relative, Win32 drive, UNC, long-prefix, native NT, virtual `/proc`/`/dev`, `/cygdrive`, trailing slash, `.`/`..`, and overlong component cases.
- Symlink tests should cover sysfile, `.lnk`, native, WSL/LX, NFS, shortcut device files, dangling targets, directory targets, no-follow flags, trailing slash semantics, `readlink`, and loop detection.
- Filesystem-specific tests should cover NTFS, NFS, AFS, MVFS, SMB/remote shares, DOS-only filename behavior, case-sensitive mounts, ACL/noacl mounts, and unreliable inode flags.
- Cwd tests should cover `getcwd`, `chdir`, `fchdir`, inaccessible directories, virtual directories, long paths, UNC cwd, native process startup from cwd, locale-triggered re-encoding, and concurrent cwd reads/writes.
- Conversion tests should cover `cygwin_conv_path`, `cygwin_create_path`, `realpath`, path-list conversions, buffer-size queries, insufficient buffers, wide/ANSI variants, and basename/dirname compatibility.
