# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/microblaze/pthreaddef.h

## Purpose
This `microblaze` header defines low-level pthread architecture constants used by NPTL stack, TCB, and thread-exit code. It records alignment requirements and provides an inline thread-exit syscall sequence where the architecture supplies one.

## Important APIs/Data Structures
- Important macros: `STACK_ALIGN`, `MINIMAL_REST_STACK`, `TCB_ALIGNMENT`, `CURRENT_STACK_FRAME`, `__exit_thread_inline`.
- Typical constants include `STACK_ALIGN`, `MINIMAL_REST_STACK`, `TCB_ALIGNMENT`, and `CURRENT_STACK_FRAME`.
- `__exit_thread_inline(val)` is defined in these headers when the architecture can issue the thread-exit system call inline.

## Control Flow
- Header-only file; control flow is macro expansion at pthread creation/exit sites.
- Stack allocation code uses the alignment and minimum-rest-stack constants; thread teardown can expand the inline exit macro.

## Dependencies
- Depends on compiler builtins such as `__builtin_frame_address` and architecture syscall/register constraints in inline assembly.
- Some variants include architecture headers such as `sysdep.h`, `stdlib.h`, or `string.h` as required by the macro bodies.

## Integration Points
- Consumed by NPTL core code that sizes stacks, aligns TCBs, and exits threads.
- Must be consistent with the same architecture's `tls.h` TCB alignment and TLS layout.

## Risks
- Too-small `MINIMAL_REST_STACK` or wrong `STACK_ALIGN` can corrupt thread startup/teardown frames.
- Inline exit syscall definitions are ABI-sensitive and can break if register constraints are wrong.
- TCB alignment must match both compiler TLS assumptions and runtime allocation.

## Test/Build Signals
- Build target pthread creation and cancellation paths for `microblaze`.
- Runtime smoke tests should create many threads with small stacks and verify clean exit without stack corruption.
