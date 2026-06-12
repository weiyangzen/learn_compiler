# Research: sources/rust/library/std/src/sys/fs/mod.rs

## Purpose
This file is the platform dispatch layer for `std::sys::fs`. It chooses the target-specific filesystem backend and exposes a uniform internal API used by `std::fs`.

## Important APIs and Data Structures
- `cfg_select!` maps target families and operating systems to backend modules: Unix/WASI, Windows, Hermit, Motor, Solid, UEFI, VexOS, or unsupported.
- It re-exports backend types: `Dir`, `DirBuilder`, `DirEntry`, `File`, `FileAttr`, `FilePermissions`, `FileTimes`, `FileType`, `OpenOptions`, and `ReadDir`.
- Wrapper functions include `read_dir`, `remove_file`, `rename`, `remove_dir`, `remove_dir_all`, `read_link`, `symlink`, `hard_link`, `metadata`, `symlink_metadata`, `set_permissions`, `set_permissions_nofollow`, `canonicalize`, `copy`, `exists`, `set_times`, and `set_times_nofollow`.
- Unix-only exports include ownership and special-file helpers such as `chown`, `fchown`, `lchown`, `mkfifo`, and sometimes `chroot`.

## Control Flow
Each public internal wrapper converts paths through `with_native_path` where that conversion is implemented, then delegates to the selected backend's function. Some operations retain FIXME paths and bypass conversion for non-Windows targets. `set_permissions_nofollow` opens with `O_NOFOLLOW` where supported and then sets permissions on the opened file.

## Dependencies
The file depends on target cfg selection, path conversion helpers, backend modules, `crate::io`, and `crate::path`. Unix-specific nofollow permission handling depends on `OpenOptionsExt` and libc flags.

## Integration Points
This is the integration boundary between public `std::fs` and platform backends. Backend functions must match the signatures re-exported here. It also controls which extension APIs are visible for target families.

## Risks
The main risk is backend API skew: every selected backend must implement the full expected surface. The FIXME comments indicate inconsistent native path conversion across platforms. Symlink and nofollow behavior depends on target cfg assumptions, especially for filesystems without symbolic links.

## Test and Build Signals
Build success across targets is the strongest signal because cfg selection compiles only the active backend. Filesystem conformance tests should verify the wrapper functions preserve error kinds and symlink behavior. Unix nofollow permission behavior needs target-specific coverage because some platforms intentionally skip `O_NOFOLLOW`.
