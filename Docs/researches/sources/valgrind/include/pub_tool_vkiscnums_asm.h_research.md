# Research: sources/valgrind/include/pub_tool_vkiscnums_asm.h

## Purpose

`pub_tool_vkiscnums_asm.h` is the assembly-compatible steering header for Valgrind syscall number definitions. It selects the correct `vki-scnums-*` header for the configured platform.

## Important APIs and Data Structures

The header defines no local APIs. It imports syscall number macros from files such as `vki-scnums-shared-linux.h`, `vki-scnums-32bit-linux.h`, architecture-specific Linux syscall headers, `vki-scnums-freebsd.h`, `vki-scnums-darwin.h`, and `vki-scnums-solaris.h`.

## Control Flow

All behavior is preprocessor selection based on `VGP_*` platform macros. Unsupported platforms fail with `#error Unknown platform`.

## Dependencies

It depends on the syscall-number headers under `include/vki`. It is included by both C-facing `pub_tool_vkiscnums.h` and assembly contexts that need raw syscall constants.

## Integration Points

Assembly syscall stubs, low-level wrappers, and C syscall formatting all rely on this header for consistent syscall number values. It complements `pub_tool_vki.h`, which provides structures and constants rather than syscall-number steering.

## Risks

Incorrect platform branching can include the wrong syscall table. Some Linux architectures include shared and 32-bit syscall files while others use architecture-specific files only, so adding a new platform requires careful ordering. The Solaris branch has a preprocessor condition written as `defined(VGP_x86_solaris) || (VGP_amd64_solaris)`, which relies on the macro being defined appropriately and is worth treating cautiously.

## Test and Build Signals

Signals include assembly and C builds across supported platforms, static assertions against known syscall numbers, syscall wrapper tests for representative calls, and unsupported-platform compile failures when no branch applies.
