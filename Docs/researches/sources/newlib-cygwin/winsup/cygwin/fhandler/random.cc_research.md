# Research: sources/newlib-cygwin/winsup/cygwin/fhandler/random.cc

## Purpose

This file implements Cygwin's `/dev/random` and `/dev/urandom` file handler behavior through `fhandler_dev_random`. It translates reads and writes on the virtual random devices into calls to Windows' `RtlGenRandom`, with a simple per-handler pseudo-random fallback/mixer used when `/dev/urandom` cannot obtain system random bytes.

## Important APIs and Data Structures

- `fhandler_dev_random::read(void *ptr, size_t& len)` is the main read entry point. It validates pointers, handles `FH_RANDOM` differently from `/dev/urandom`, and reports failure by setting `len` to `(size_t)-1`.
- `fhandler_dev_random::write(const void *ptr, size_t len)` accepts entropy-like user bytes, runs a bounded copy through `RtlGenRandom`, mixes the result into `pseudo`, and returns the caller's original length on success.
- `fhandler_dev_random::pseudo_read` and `pseudo_write` update the internal `pseudo` state using `PSEUDO_MULTIPLIER` and `PSEUDO_SHIFTVAL`.
- Constants `RESEED_INTERVAL`, `PSEUDO_MULTIPLIER`, and `PSEUDO_SHIFTVAL` define the system random churn and fallback generator.
- `dev() == FH_RANDOM` is the key branch separating `/dev/random` from `/dev/urandom`.

## Control Flow

Reads return immediately for zero length and reject null buffers with `EINVAL`. For `/dev/random`, the code allocates a `RESEED_INTERVAL` dummy buffer, repeatedly calls `RtlGenRandom` on that dummy buffer, then calls `RtlGenRandom` on the user buffer starting at each 512-byte offset. For `/dev/urandom`, it makes a single `RtlGenRandom` call and falls back to `pseudo_read` if that call fails. Structured exception handling catches bad user buffers as `EFAULT`.

Writes reject null nonzero buffers, cap the entropy-mixing copy to 4096 bytes, copy user bytes into a local buffer because `RtlGenRandom` mutates its buffer argument, and then call `RtlGenRandom` over that local buffer. `/dev/random` treats failure as a write error; both devices mix the resulting local bytes into `pseudo`.

## Dependencies

The implementation depends on Cygwin fhandler infrastructure from `fhandler.h`, errno helpers from `cygerrno.h`, device identity from `path.h`, and heap/process context headers such as `cygheap.h`, `dtable.h`, and `child_info.h`. Its operating-system entropy source is `RtlGenRandom` from `<ntsecapi.h>`. It also relies on Cygwin's `__try`/`__except` exception wrappers to convert invalid user memory access into syscall-style errors.

## Integration Points

This handler is selected by Cygwin device dispatch for `/dev/random` and `/dev/urandom`. It integrates with POSIX-style read/write syscall return conventions by mutating `size_t& len` for reads and returning `ssize_t` for writes. The file relies on the fhandler device code (`dev()` and `FH_RANDOM`) to know which random device node is being accessed.

## Risks

The `/dev/random` loop calls `RtlGenRandom((PBYTE) ptr + offset, len - offset)` for each 512-byte offset, so later iterations request the remaining suffix rather than a fixed 512-byte block; that may be intentional but is a surprising reseeding pattern. The pseudo generator is only a fallback/mixer and should not be treated as cryptographic strength. The variable-length stack buffer in `write` is bounded to 4096 bytes but still depends on compiler support. Error reporting for some `RtlGenRandom` failures sets failure return values without always mapping a fresh Windows error to errno.

## Test and Build Signals

Build coverage should compile this file with the rest of `winsup/cygwin` and verify access to `RtlGenRandom` declarations. Runtime tests should cover zero-length reads/writes, null pointer error paths, large reads, `/dev/random` vs `/dev/urandom` behavior, and write return length semantics. Entropy quality is external to unit tests, but regression tests can assert nonconstant output and successful reads under normal Windows conditions.
