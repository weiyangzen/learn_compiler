# Research: sources/newlib-cygwin/winsup/utils/mount.cc

## Purpose
`mount.cc` implements the Cygwin `mount` utility: showing current mounts, adding a mount point, mounting entries from fstab, changing/showing the cygdrive prefix, and emitting fstab-compatible mount entries.

## Important APIs/Data Structures
- `do_mount` validates mountpoint paths, applies remote-share `notexec` defaulting, and calls `mount`.
- `from_fstab` and `do_mount_from_fstab` parse `/etc/fstab` and `/etc/fstab.d/$USER` using `from_fstab_line`.
- `mount_entries`, `show_mounts`, `mount_already_exists`, `change_cygdrive_prefix`, and `show_cygdrive_info` implement command modes.
- The shared `mount_table`/`mnt_t` structures from `path.h` hold parsed fstab entries.

## Control Flow
`main` parses command options into a single requested action, converts mount option strings through `cygwin_internal(CW_CVT_MNT_OPTS)`, validates executable option combinations, and dispatches. No arguments shows current mounts. `-a` mounts all fstab entries. `-m` prints fstab recreation entries. `-c` changes cygdrive prefix, `-p` shows it, a single POSIX argument mounts the matching fstab entry, and a Win32/POSIX pair creates a new mount unless an equivalent mount already exists.

## Dependencies
The file depends on Cygwin mount APIs (`mount`, `setmntent`, `getmntent`), `cygwin_internal` mount option helpers, Win32 drive type checks, and the shared `path.h` fstab parser contract.

## Integration Points
The utility shares fstab parsing with the path layer through `from_fstab_line` and consumes `mount_table` entries produced from `/etc/fstab` and `/etc/fstab.d/$USER`.

## Risks
Mount operations require appropriate permissions and can affect global or user mount state. Remote-share detection changes default exec behavior unless `--force` is used. Existing mount masking between user/system mounts is subtle. The source snapshot contains a duplicated `options` initialization line, which should be reviewed before build changes.

## Test/Build Signals
Source-visible build signals are the Cygwin mount, mntent, Windows, getopt, and `path.h` includes. Runtime smoke tests include `mount`, `mount -m`, `mount -p`, `mount -a`, `mount -o binary <win32> <posix>`, and invalid option combinations such as `exec,notexec`.
