# Research: sources/newlib-cygwin/winsup/utils/path.cc

## Purpose
`path.cc` is the shared path compatibility layer for Cygwin utilities, especially MinGW tools that cannot depend directly on Cygwin DLL path conversion. It reads Cygwin mount/fstab state, translates POSIX paths to Win32 paths, recognizes Cygwin symlinks, and provides minimal `setmntent`/`getmntent` shims for diagnostic output.

## Important APIs/Data Structures
- `mnt_t mount_table[255]` and `max_mount_entry` hold parsed mount entries.
- `cygpath` and `cygpath_rel` convert POSIX or relative POSIX paths into native Win32 paths.
- `from_fstab_line` parses one fstab line into `mnt_t`.
- `is_exe`, `is_symlink`, `readlink`, `get_word`, and `get_dword` inspect executable/symlink file handles.
- `win_shortcut_hdr` and shortcut constants recognize Cygwin/U-Win `.lnk` symlinks.
- In MinGW mode, local `setmntent` and `getmntent` expose the synthetic mount table as `struct mntent` records.

## Control Flow
Path conversion lazily calls `read_mounts` the first time `cygpath` needs mount state. Normal MinGW `read_mounts` derives the Cygwin installation root from `cygwin_dll_path`, the executable location, or setup registry keys; seeds default `/`, `/usr/bin`, `/usr/lib`, and cygdrive entries; reads system and user fstab; then sorts mounts. `cygpath` resolves relative inputs through the current Win32 cwd, finds the longest matching POSIX mount prefix, handles cygdrive specially, concatenates the native suffix, and normalizes slashes and `.\` segments.

## Dependencies
The file depends on Win32 file, registry, and path APIs, Cygwin mount flags from headers, `mntent.h`, optional `cygwin_internal(CW_CVT_MNT_OPTS)` when `FSTAB_ONLY` is defined, and test hooks from `testsuite.cc` when `TESTSUITE` is defined.

## Integration Points
The listed MinGW forwarding source includes this implementation, and `mount.cc` consumes the same `from_fstab_line`/`mount_table` contract through `path.h`. Conditional sections in this file support normal, `TESTSUITE`, and `FSTAB_ONLY` compilation modes.

## Risks
Mount-table capacity is fixed at 255 entries. Symlink and PE probing read binary structures manually and rely on file attributes. Fstab parsing mutates the input line and has strict field expectations. Installation-root discovery has several fallbacks and can return no mounts if all fail. The source snapshot contains duplicated lines in a few locations, suggesting careful build verification is needed.

## Test/Build Signals
The strongest direct test signal in the listed files is `testsuite.cc`, which validates `cygpath` conversions against `testsuite.h` fixtures. Indirect signals include successful `cygcheck` path/dependency checks, `strace -o` output path conversion, and `mount -m`/`mount -a` fstab parsing.
