# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/bits/atomic.h

## Purpose

Defines Xtensa atomic integer typedefs and low-level atomic operation macros for libc internals.

## Important APIs/Data Structures

Types include `atomic32_t`, `uatomic32_t`, `atomic64_t`, `atomicptr_t`, and max-width variants. Macros implement 32-bit compare-and-exchange, exchange, exchange-and-add/sub, decrement-if-positive, bit operations, and barriers using either exclusive load/store or `s32c1i`; 8/16-bit CAS aborts because Xtensa only supports 32-bit forms.

## Control Flow

Preprocessor selection chooses `XCHAL_HAVE_EXCLUSIVE` first, `XCHAL_HAVE_S32C1I` second, otherwise build-time unsupported behavior. Runtime macro control loops retry failed conditional stores until they succeed or detect a mismatched old value.

## Dependencies

Depends on `bits/xtensa-config.h`, `<inttypes.h>`, Xtensa memory-order instructions such as `memw`, and compiler GNU statement expressions.

## Integration Points

Integrated with libc locking, reference counts, pthread/NPTL support, and any shared atomic primitive users.

## Risks

The risk is hardware-feature mismatch: selecting an instruction not present in the configured Xtensa core fails at assembly or runtime. 64-bit typedefs exist but primitive operations are 32-bit-centered.

## Test/Build Signals

Signals are cross-compilation for configurations with exclusive and `s32c1i` atomics plus threaded stress tests for locks/refcounts.
