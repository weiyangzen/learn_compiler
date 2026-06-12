# Research: sources/newlib-cygwin/newlib/libc/stdlib/arc4random.c

## Purpose
`arc4random.c` implements OpenBSD-style `arc4random` and `arc4random_buf` using a ChaCha keystream generator with periodic reseeding and backtracking resistance.

## Important APIs/Data Structures
`arc4random(void)` returns a `uint32_t`; `arc4random_buf(void *, size_t)` fills caller storage. Internal APIs include `_rs_init`, `_rs_stir`, `_rs_stir_if_needed`, `_rs_rekey`, `_rs_random_buf`, and `_rs_random_u32`. Data structures are `struct _rs` with `rs_have`/`rs_count` and `struct _rsx` with `chacha_ctx` plus `rs_buf`.

## Control Flow
Public calls lock unless single-threaded, then request bytes or a u32. The generator detects forks, stirs from `getentropy` when uninitialized or reseed count is exhausted, initializes or rekeys ChaCha state, fills the keystream buffer, immediately derives a new key/IV from the front of the buffer, zeros consumed keystream bytes, and decrements randomized reseed budget.

## Dependencies
It depends on `chacha_private.h`, `arc4random.h`, `getentropy`, `explicit_bzero`, `_exit`, `_ARC4_LOCK` hooks, `_ARC4RANDOM_*` machine overrides, and standard integer/string/signal headers.

## Integration Points
`arc4random_uniform.c` consumes `arc4random()`. Ports can override allocation, fork detection, failure policy, and storage through `machine/_arc4random.h` macros included by `arc4random.h`.

## Risks
Entropy failure invokes `_getentropy_fail`, normally `SIGKILL`, so targets must provide reliable entropy. Fork detection is port-hook dependent. Correct zeroization of seed and keystream bytes is security-critical, as is locking around global state.

## Test/Build Signals
Tests should check nonzero/random-looking output, buffer filling across `RSBUFSZ` boundaries, reseed paths, lock compilation with and without `__SINGLE_THREAD__`, and port hook behavior for allocation/fork/failure.
