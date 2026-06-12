# Research: sources/newlib-cygwin/libgloss/mips/uhi/uhi_stat.h

## Purpose
Defines the UHI wire-format file metadata structure used by fstat translation code.

## Important APIs/Data Structures
Defines `struct uhi_stat` with device, inode, mode, link count, uid/gid, rdev, size, atime/mtime/ctime plus spare fields, block size, blocks, and trailing spare fields. Most wide fields are `unsigned long long`.

## Control Flow
No executable logic; it is a structure definition.

## Dependencies
Includes `<stdio.h>` and `<time.h>`, though the structure itself uses fixed C integer types rather than `time_t`.

## Integration Points
Included by `uhi_fstat.c`, `yamon_fstat.c`, and `uhi_stat.c` to translate monitor/UHI metadata into `struct stat`.

## Risks
This structure is an ABI contract with the monitor/host. Field order, width, and padding must not drift. It lacks include guards, so repeated inclusion could be fragile.

## Test/Build Signals
Compile fstat translators under all ABIs and check static layout assertions. Runtime tests should compare file size, mode, and timestamp fields from host files.
