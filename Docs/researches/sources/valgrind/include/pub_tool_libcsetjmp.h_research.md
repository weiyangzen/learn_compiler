# Research: sources/valgrind/include/pub_tool_libcsetjmp.h

## Purpose

`pub_tool_libcsetjmp.h` provides a minimal, tool-facing setjmp/longjmp abstraction that saves and restores host integer registers reliably across platforms.

## Important APIs and Data Structures

The key macros are `VG_MINIMAL_JMP_BUF(name)`, `VG_MINIMAL_SETJMP(env)`, and `VG_MINIMAL_LONGJMP(env)`. Several platforms declare custom `VG_MINIMAL_SETJMP` and `VG_MINIMAL_LONGJMP` functions with architecture-specific buffer arrays. The fallback uses `jmp_buf`, `__builtin_setjmp`, and `__builtin_longjmp`.

## Control Flow

Code allocates a jump buffer with `VG_MINIMAL_JMP_BUF`, calls `VG_MINIMAL_SETJMP`, and checks whether the returned word is zero or nonzero. `VG_MINIMAL_LONGJMP` resumes the saved state and does not return normally.

## Dependencies

It includes `pub_tool_basics.h` for `UWord`, `UInt`, and `ULong`, and external `<setjmp.h>` for fallback `jmp_buf`. It depends heavily on `VGP_*` platform macros and compiler attributes such as `returns_twice`, `noreturn`, and x86 `regparm`.

## Integration Points

This abstraction is used where Valgrind needs non-local control transfer without trusting every compiler/platform implementation of builtin setjmp. It integrates with assembly or platform-specific implementations for selected architectures.

## Risks

The facility is intentionally minimal and guarantees only integer-register preservation, not full libc `setjmp` semantics. The x86 `regparm(1)` attributes are documented as critical. Using raw `jmp_buf` or builtins bypasses platform fixes and can reintroduce known failures.

## Test and Build Signals

Signals include setjmp/longjmp smoke tests per supported host, compiler attribute warnings, architecture-specific buffer size correctness, and regression coverage for platforms where builtin setjmp was unreliable.
