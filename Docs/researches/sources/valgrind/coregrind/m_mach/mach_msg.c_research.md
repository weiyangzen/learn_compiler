# Research: sources/valgrind/coregrind/m_mach/mach_msg.c

## Purpose

`mach_msg.c` reimplements Darwin `mach_msg` behavior used by Valgrind, including userspace retry handling for interrupted Mach sends/receives. For newer Darwin versions it also adapts legacy `mach_msg` calls to `mach_msg2`.

## Important APIs and Data Structures

- Public `mach_msg(...)` wraps `mach_msg_trap` on older Darwin versions or translates to `mach_msg2` on Darwin 13+.
- On Darwin 13+, public `mach_msg2(...)` wraps `mach_msg2_trap`.
- Local `mach_msg_vector_t` and `mach_msg_option64_t` definitions fill gaps where headers do not define newer interfaces.
- `LIBMACH_OPTIONS` and `LIBMACH_OPTIONS64` identify interrupt options implemented in userspace rather than passed directly to the kernel.
- `mach_msg_options_after_interruption` rewrites options for receive-only retry after a combined send/receive interruption.

## Control Flow

Both message wrappers first call the trap with libmach-interrupt options cleared. If the result succeeds, they return immediately. If send interruption is not requested by the caller, they retry `MACH_SEND_INTERRUPTED` until it resolves. If receive interruption is not requested, they retry `MACH_RCV_INTERRUPTED`; after a combined send/receive, retries clear the send option and use zero send size because the send half has already completed or failed.

For Darwin 13+, `mach_msg` derives descriptor count for complex sends, packs pairs of 32-bit arguments into 64-bit `mach_msg2` arguments, and sets `MACH64_SEND_KOBJECT_CALL`.

## Dependencies

The file is Darwin-only and depends on `config.h` for `DARWIN_VERS`, core basics, public Mach declarations, and Mach port/message headers. It depends on assembly trap symbols supplied by the Darwin Mach trap files.

## Integration Points

This wrapper sits under MIG and Mach service calls used by Valgrind itself on Darwin. `mach_basics.c` provides reply-port support, and the trap assembly files provide `mach_msg_trap` and, on newer Darwin, `mach_msg2_trap`.

## Risks

The Darwin 13+ compatibility layer manually defines constants and struct layouts, so SDK or kernel ABI changes can break it. Retry logic must match libmach semantics exactly; otherwise RPC calls may duplicate sends or lose receives after interruptions. Vector-message handling depends on correctly locating `mach_msg_base_t` and descriptor counts.

## Test and Build Signals

Signals include Darwin builds across pre- and post-Darwin-13 configurations, successful MIG calls under signal interruption, correct behavior for combined send/receive RPCs, and no kernel fast-path regressions from passing userspace-only interrupt bits into traps.
