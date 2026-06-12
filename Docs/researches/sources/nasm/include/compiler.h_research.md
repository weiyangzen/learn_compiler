# Research: sources/nasm/include/compiler.h

## Purpose
`compiler.h` is NASM's foundational portability header. It selects configuration headers, normalizes compiler/platform capabilities, defines common attributes and inline behavior, provides fallback libc declarations/helpers, and exposes integer/endian setup.

## Important APIs/Data Structures
- Includes generated or platform config headers and then integer, stdlib, stdio, string, errno, and optional system headers.
- Defines size-format macros (`PRIz*`), endian overrides, and `X86_MEMORY`.
- Provides fallback `bool`, `offsetof`, `container_of`, `mempcpy`, `mempset`, `va_copy`, `unreachable`, and faked standard prototypes.
- Defines compiler-hint and attribute macros such as `likely`, `unlikely`, `prefetch`, `safe_alloc`, `fatal_func`, and printf annotations.
- Declares global `_progname`.

## Control Flow
All logic is compile-time preprocessing. The header probes compiler/config macros to choose correct includes, fallbacks, inline semantics, attributes, and platform-specific behavior.

## Dependencies
It depends on `autoconf/attribute.h` and one of `config/config.h`, `config/msvc.h`, `config/watcom.h`, or `config/unknown.h` plus `config/unconfig.h`. If `<inttypes.h>` is unavailable it includes `nasmint.h`.

## Integration Points
This header is intended to be included before other NASM headers. Every listed C header or implementation either includes it directly or transitively, so its macros affect ABI, diagnostics, allocation attributes, and inline definitions project-wide.

## Risks
Because it is foundational, changes can break all targets. The Watcom switch hack rewrites `switch`/`default` macros globally for that compiler. Endian and `X86_MEMORY` detection affect binary correctness and alignment safety.

## Test/Build Signals
The primary signal is a full matrix build across GCC/Clang/MSVC/Watcom-style environments and configured/unconfigured builds. Warnings around printf formats, inline functions, and missing libc declarations should be treated as portability regressions.
