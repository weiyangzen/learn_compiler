# Research: sources/valgrind/include/pub_tool_vki.h

## Purpose

`pub_tool_vki.h` is the tool-facing top-level steering header for Valgrind kernel-interface types and constants. It selects the correct `vki/` headers for the target OS and selected platform extras.

## Important APIs and Data Structures

This header declares no local functions or structs. It imports OS-specific `VKI_` constants and `vki_` types from `vki-linux.h`, `vki-linux-drm.h`, `vki-linux-io_uring.h`, `vki-linux-landlock.h`, `vki-darwin.h`, `vki-solaris.h`, or `vki-freebsd.h`. On x86 and amd64 Linux it also includes `vki-xen.h`.

## Control Flow

All behavior is compile-time selection through `VGO_*` and selected `VGP_*` macros. Unsupported OS combinations fail through `#error`.

## Dependencies

It depends on the platform-specific headers under `include/vki`. Tool code should include this top-level header rather than including those files directly.

## Integration Points

File, process, signal, syscall, and option helpers use `vki_` structures from this header. It is the shared ABI layer between Valgrind and the guest kernel interface.

## Risks

Directly including nested `vki/` files can bypass intended platform selection. Kernel structure definitions can differ from libc structures, so callers must not mix them. New OS support requires adding branches here.

## Test and Build Signals

Signals include full builds for Linux, Darwin, Solaris, and FreeBSD targets, syscall wrapper structure-size tests, and compile checks for optional Linux DRM, io_uring, landlock, and Xen declarations.
