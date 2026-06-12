# Research: sources/newlib-cygwin/winsup/utils/umount.cc

## Purpose

`umount.cc` implements Cygwin's `umount` utility. It can unmount a single POSIX mount path or remove all user mounts with `--remove-user-mounts`.

## Important APIs and Data Structures

- CLI options are `--help`, `--remove-user-mounts`, and `--version`.
- `cygwin_umount()` performs the actual unmount.
- `setmntent()`, `getmntent()`, and `endmntent()` iterate mount-table entries.
- `mntent` fields `mnt_type`, `mnt_opts`, and `mnt_dir` identify user mounts and options.

## Control Flow

`main()` requires at least one argument, parses options, and either dispatches to `remove_all_user_mounts()` or unmounts exactly one path with `MOUNT_SYSTEM` as the default flag. `remove_all_user_mounts()` iterates all mounts, unmounts entries whose type starts with `user` and lack the `noumount` option, then restarts enumeration after each removal because the table changed.

## Dependencies

The utility depends on Cygwin mount APIs, mount table enumeration, getopt, errno reporting, and Cygwin version definitions.

## Integration Points

It is the removal counterpart to Cygwin mount-management tools. The all-user-mount cleanup path relies on mount table semantics and respects `noumount`.

## Risks

Unmounting active mounts can fail with errno-specific errors. Restarting enumeration after each deletion avoids stale iterators but can be inefficient on large tables. The default single-path unmount uses `MOUNT_SYSTEM`, so behavior is tied to Cygwin's system/user mount model.

## Test and Build Signals

Build signals include `sys/mount.h` and `mntent.h` support. Runtime signals include correct usage failures for ambiguous arguments, successful removal of a test mount, preservation of `noumount` entries during `-U`, and useful errno output on failure.
