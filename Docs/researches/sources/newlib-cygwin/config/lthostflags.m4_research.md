# Research: sources/newlib-cygwin/config/lthostflags.m4

## Purpose

`lthostflags.m4` computes host-specific libtool flags, primarily for Windows-like targets that need no-undefined shared libraries and DLL install directories.

## Important APIs and Data Structures

- `ACX_LT_HOST_FLAGS([default_flags])` is the only macro.
- It requires `AC_CANONICAL_SYSTEM`.
- It substitutes `lt_host_flags`.

## Control Flow

The macro checks the canonical host. For Cygwin and MinGW, it sets `lt_host_flags` to `-no-undefined` plus a `-bindir` pointing at `$(toolexeclibdir)` for cross-host builds or `$(bindir)` for native builds. Other hosts receive the caller-provided default flags.

## Dependencies

It depends on host triplets, `with_cross_host`, and Makefile variables `toolexeclibdir` and `bindir`. It assumes libtool understands the emitted flags.

## Integration Points

Generated Makefiles use `lt_host_flags` in libtool link commands for host or target libraries. The bindir selection controls where Windows DLLs are installed.

## Risks

Misclassifying native versus cross-host builds can place DLLs in the wrong directory. Non-Windows hosts rely entirely on the caller's default argument, so missing defaults produce empty flags.

## Test and Build Signals

Cygwin/MinGW configure output should substitute `-no-undefined` and the correct bindir. Shared-library builds should link without undefined-symbol errors and install DLLs alongside the expected executables.
