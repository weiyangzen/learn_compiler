# Research: sources/newlib-cygwin/config/largefile.m4

## Purpose

`largefile.m4` wraps `AC_SYS_LARGEFILE` with GCC/binutils-specific Solaris behavior. It keeps large-file support decisions consistent across directories that share binary interfaces.

## Important APIs and Data Structures

- `ACX_LARGEFILE` is the sole macro.
- It requires canonical host and target names.
- It invokes `AC_PLUGINS` because the Solaris large-file default depends on plugin support.
- It may set `enable_largefile=no` before calling `AC_SYS_LARGEFILE`.

## Control Flow

The macro canonicalizes host and target, initializes plugin detection, then checks for native 32-bit SPARC or x86 Solaris hosts. On those systems, when plugins are disabled and the user has not explicitly requested large files, it disables large-file support to preserve procfs support. It then delegates to standard Autoconf large-file handling.

## Dependencies

It depends on `AC_CANONICAL_HOST`, `AC_CANONICAL_TARGET`, `AC_PLUGINS`, `AC_SYS_LARGEFILE`, the `plugins` variable, and host/target triplets.

## Integration Points

Packages using BFD or ELF core/procfs support call this wrapper instead of raw `AC_SYS_LARGEFILE`. The resulting large-file defines affect file offsets and structures across configured directories.

## Risks

The Solaris exception is intentionally narrow but affects ABI-relevant type sizes. Removing or changing it can make directories disagree on structure layouts or lose procfs-backed ELF core routines. Because plugin state influences the default, ordering with plugin configure options matters.

## Test and Build Signals

Configure logs should show standard large-file checks after plugin initialization. Native 32-bit Solaris builds without plugins should default large-file support off unless `--enable-largefile` was explicit; other hosts should follow standard Autoconf behavior.
