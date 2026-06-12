# Research: sources/rust/src/tools/miri/src/shims/unix/linux_like/syscall.rs

## Purpose

This file implements Miri's Linux-like `syscall` variadic foreign item dispatcher for the small syscall subset that Rust code and common dependencies need under interpretation. It translates raw syscall numbers into existing shim operations instead of attempting a general kernel syscall ABI.

## Important APIs and Data Structures

- `syscall(...)` is the only exported entry point. It validates the C variadic shim signature, reads the syscall number, extracts only the varargs needed for the selected syscall, and writes the return value into `dest`.
- Supported syscall constants are read from target libc with `eval_libc`: `SYS_getrandom`, `SYS_futex`, `SYS_eventfd2`, `SYS_gettid`, and `SYS_accept4`.
- The implementation delegates to `gen_random`, Linux-like `futex`, `eventfd`, Unix environment/thread id support through `unix_gettid`, and socket `accept4`.
- `check_min_vararg_count` is the safety gate for ensuring all required variadic operands are present and type-checked up to the highest consumed argument.

## Control Flow

The function first accepts a lenient C variadic signature and separates the fixed syscall-number operand from the varargs. It evaluates target-specific syscall numbers from libc, reads the requested syscall id, and branches on it. `SYS_getrandom` reads buffer, length, and flags, fills the target buffer with Miri PRNG bytes, and returns the byte count. `SYS_futex` hands the varargs and destination to the futex shim. `SYS_eventfd2` creates an eventfd and returns its fd. `SYS_gettid` returns Miri's Unix thread id. `SYS_accept4` extracts socket/address/length/flags and delegates to the socket accept path, preserving the syscall return-width nuance in the socket shim. Any unknown syscall number is reported as unsupported.

## Dependencies

The file depends on Miri's interpreter context, target libc constant evaluation, shim signature checking, signal vararg helpers, Unix env/thread helpers, Linux-like eventfd and futex implementations, and Unix socket support. It relies on the target ABI through `FnAbi`, `Ty`, `Symbol`, and `CanonAbi::C`.

## Integration Points

This dispatcher is reached from foreign item emulation for Linux-like targets when code calls libc's generic `syscall`. It connects low-level Rust library needs such as `HashMap` seeding through `getrandom`, synchronization through futex, Android-style `accept4` calls, and eventfd-based primitives to the higher-level Miri shims that actually model behavior.

## Risks

The supported syscall list is intentionally tiny; new std/libc behavior can fail with "unsupported syscall number". Varargs are deliberately lenient, so every branch must check enough operands before reading them. Return value widths matter because syscall returns may be `long` while the delegated C shim may normally return `int`. Flag handling is narrow, especially for `getrandom`, where currently supported flags are read but have no behavioral effect.

## Test and Build Signals

Build signals are successful compilation of Linux-like Miri targets with the imported shim traits in scope. Runtime signals include interpreted `HashMap` creation using `getrandom`, futex-using synchronization tests, eventfd tests, `pthread_self`/thread-id consumers using `SYS_gettid`, Android `accept4` through `syscall`, and clear unsupported diagnostics for unmodeled syscall numbers.
