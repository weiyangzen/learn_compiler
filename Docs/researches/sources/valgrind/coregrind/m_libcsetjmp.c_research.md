# Research: sources/valgrind/coregrind/m_libcsetjmp.c

## Purpose

`m_libcsetjmp.c` implements Valgrind's minimal `setjmp`/`longjmp` pair for core use. It avoids libc and compiler builtins on most targets by saving just enough register state for Valgrind's control-flow needs.

## Important APIs and Data Structures

- The public symbols are `VG_MINIMAL_SETJMP` and `VG_MINIMAL_LONGJMP`, with buffer layout defined by `pub_core_libcsetjmp.h`.
- Implementations are selected for PPC32, PPC64 big/little endian, AMD64, x86, MIPS32, MIPS64, nanoMIPS, s390x, clang arm64 Linux, and arm64 FreeBSD.
- Saved state commonly includes callee-saved general registers, stack pointer, frame/base pointer, link or return address, and on some targets condition register, global pointer, or floating-point callee-saved registers.

## Control Flow

Each `SETJMP` implementation stores architecture-specific state into the caller-provided jump buffer and returns zero. Each `LONGJMP` restores that state and returns to the saved return address as if `SETJMP` had returned again, with a nonzero result. AMD64 and x86 restore the saved return address and jump to it after adjusting the stack pointer; MIPS and arm64 variants restore link registers and branch/return normally.

## Dependencies

The file depends only on core basics and the minimal setjmp public header, but it encodes ABI contracts from many targets directly in inline assembly. The build system must compile it without link-time optimization, as noted in the file header.

## Integration Points

This module supports core code that needs non-local exits before or without libc facilities. It is tied to platform-specific buffer sizes and offsets in `pub_core_libcsetjmp.h`, and any mismatch between that header and these assembly stores/loads is fatal.

## Risks

The main risks are ABI drift, wrong buffer offsets, missing callee-saved state, or compiler/linker transformations around inline assembly. Some implementations intentionally do not preserve all libc `setjmp` state, such as signal masks, because this is a minimal internal API. Darwin symbol naming differs from ELF targets and must remain correct.

## Test and Build Signals

Strong signals are successful per-architecture builds with LTO disabled for this file and runtime tests that verify `VG_MINIMAL_SETJMP` returns zero initially and nonzero after `VG_MINIMAL_LONGJMP` while preserved registers, stack, and control flow remain valid.
