# Research: sources/uclibc-ng/utils/ldconfig.c

## Purpose
Implements uClibc `ldconfig`: scans library directories, updates soname symlinks, and optionally writes or prints the dynamic loader cache.

## Important APIs/Data Structures
- Global mode flags: `debug`, `verbose`, `libmode`, `nolinks`, `nocache`, `chroot_dir`, `byteswap`.
- `needed_tab[]` maps well-known libc sonames to cache library types.
- `is_shlib()` detects `.so` files, reads a.out/ELF headers, obtains SONAME through included `readsoname2.c`, and classifies library type.
- `struct lib` tracks best candidate per soname while scanning a directory.
- With cache support, `liblist_t`, `header_t`, and `libentry_t` accumulate and serialize cache entries.

## Control Flow
`main()` parses options (`-D`, `-v`, `-q`, `-n`, `-N`, `-X`, `-l`, `-p`, `-f`, `-C`, `-r`), optionally chroots or simulates chroot, then either prints cache, manually links listed libraries, or scans command-line/default/configured directories. `scan_dir()` calls `is_shlib()` for each entry, picks the highest version per soname via `libcmp()`, calls `link_shlib()`, and adds cache entries. `cache_write()` writes a temporary cache and renames it atomically.

## Dependencies
Depends on `porting.h`, ELF/a.out structures, `readsoname2.c`, `chroot_realpath()`, directory/stat/file APIs, symlink operations, mmap for cache printing, and ldso cache macros when enabled.

## Integration Points
Built when shared library support is enabled. Its cache format and search directories must match uClibc ldso expectations. `utils/Makefile.in` adds `chroot_realpath.c` as a dependency and can build static `ldconfig`.

## Risks
Many path buffers use fixed `BUFFER_SIZE`/`PATH_MAX` with `sprintf`. Filesystem scans have inherent races between stat, open, unlink, and symlink creation. Cache byte order handling is global and can fall back to host byte order on mixed inputs. Chroot simulation depends on `chroot_realpath()` correctness.

## Test/Build Signals
Tests should create temporary library directories with versioned `.so` files and SONAMEs, verify symlink updates, debug/no-link/no-cache modes, cache creation/printing, alternate config/cache paths, `-r` behavior, and static vs dynamic build configurations.
