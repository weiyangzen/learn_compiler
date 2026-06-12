# Research: sources/newlib-cygwin/winsup/cygwin/libc/getentropy.cc

## Purpose

`getentropy.cc` supplies Cygwin implementations of `getentropy` and `getrandom` using the Windows cryptographic random generator exposed as `RtlGenRandom`.

## Important APIs/Data Structures

Public C symbols are `getentropy(void *ptr, size_t len)` and `getrandom(void *ptr, size_t len, unsigned int flags)`. `getentropy` enforces the BSD 256-byte maximum. `getrandom` accepts only `GRND_NONBLOCK` and `GRND_RANDOM`, clamps request length to Linux-compatible maxima, and returns the byte count actually requested from `RtlGenRandom`.

## Control Flow

`getentropy` validates length, enters a Cygwin structured exception block, calls `RtlGenRandom`, maps failure to `EIO`, and returns zero on success. `getrandom` validates flags, clamps `len`, calls the same generator in an exception-protected block, and returns `len` on success.

## Dependencies

Dependencies include `winsup.h`, `ntsecapi.h`, `sys/random.h`, `cygtls.h`, `ntdll.h`, `RtlGenRandom`, `MIN`, `debug_printf`, `set_errno`, and the `__try`/`__except` Cygwin exception macros.

## Integration Points

These functions are libc entropy entry points used by applications expecting BSD or Linux interfaces. They integrate Windows randomness into the POSIX ABI while keeping Cygwin errno and fault behavior.

## Risks

Risks are invalid user pointers, generator failure, and compatibility expectations around blocking flags. `GRND_RANDOM` does not change the backend entropy source here; it only changes the maximum returned length. `EFAULT` handling is delegated to the exception wrapper.

## Test/Build Signals

Build signals are C++ compilation with Cygwin internals and `RtlGenRandom` availability. Tests should cover `len > 256` for `getentropy`, invalid `getrandom` flags, zero-length calls, fault handling if supported by the harness, and nonconstant output length/content sanity.
