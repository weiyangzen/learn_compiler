# Research: sources/valgrind/include/pub_tool_basics.h

## Purpose

`pub_tool_basics.h` is the foundational public header that every Valgrind tool C file is expected to include. It centralizes primitive Valgrind-visible types, symbol prefixing, platform-sensitive syscall result handling, word-size/endian helpers, compiler attributes, and small generic macros.

## Important APIs and Data Structures

The header defines `VG_` and `ML_` name-prefix macros, word-sized types such as `UWord`, `Word`, `SSizeT`, `PtrdiffT`, `OffT`, and `Off64T`, plus common opaque identifiers such as `ThreadId` and `DiEpoch`. `Alloc_Fn_t` and `Free_Fn_t` define allocator callbacks used by many container headers. `SysRes` abstracts syscall return values differently for Linux, MIPS Linux, Darwin, FreeBSD, and Solaris, with inline accessors `sr_isError`, `sr_Res`, `sr_ResHI`, `sr_ResEx`, `sr_Err`, and `sr_EQ`. It also provides `VG_WORDSIZE`, endian markers, `offsetof`, `container_of`, `vg_alignof`, `VG_REGPARM`, `PRINTF_CHECK`, branch prediction macros, `CONST_CAST`, `ASSUME_ALIGNED`, `STATIC_ASSERT`, `VG_MAX`, and `VG_MIN`.

## Control Flow

There is no module-level runtime flow. Compile-time flow is dominated by `#if` platform selection for `OffT`, `SysRes`, endian definitions, and compiler attributes. Runtime-like behavior exists only in inline helpers, especially `DiEpoch_INVALID`, `is_DiEpoch_INVALID`, and the `SysRes` accessors.

## Dependencies

It depends on `libvex_basictypes.h` for VEX primitive types and on `<stdarg.h>` for varargs declarations. Many other public tool headers depend on this one for `VG_`, `ThreadId`, `Addr`, `SizeT`, and allocator callback types.

## Integration Points

This header is the common ABI vocabulary between tools, coregrind public APIs, VEX-facing code, syscall wrappers, debug-info APIs, error reporting, allocators, and containers. Its symbol-prefix macros must match the assembly variant in `pub_tool_basics_asm.h`.

## Risks

The main risks are platform conditional drift, incorrect interpretation of `SysRes`, and accidental misuse of the returned syscall fields on OSes with double-word results. Changing core typedefs or name-prefix macros would affect nearly every tool-facing header. `sr_EQ` has platform-specific edge cases, including special MIPS pipe handling and a Solaris expression whose precedence must be treated carefully.

## Test and Build Signals

Useful signals are full Valgrind tool builds across supported `VGO_*` and `VGP_*` targets, compile checks for both C and assembly users, syscall-wrapper tests that exercise success and error `SysRes` values, and warnings from `PRINTF_CHECK`, `STATIC_ASSERT`, or unsupported-platform `#error` branches.
