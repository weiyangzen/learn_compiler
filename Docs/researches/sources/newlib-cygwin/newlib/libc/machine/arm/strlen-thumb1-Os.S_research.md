# Research: sources/newlib-cygwin/newlib/libc/machine/arm/strlen-thumb1-Os.S

## Purpose
Provides the smallest Thumb-1 `strlen` implementation for ARM size-optimized builds and ARMv6-M-compatible Thumb-1 environments.

## Important APIs/Data Structures
Exports `strlen`. The input pointer is in `r0`, index/count is in `r3`, loaded byte is in `r2`, and `r0` is overwritten with the final length.

## Control Flow
A byte loop loads `str[index]`, increments the index, and repeats until it sees NUL. It returns `index - 1` through `r0`.

## Dependencies
Depends on Thumb-1 syntax, `.arch armv4t`, EABI attributes, and no external helpers. It defines its own simple `def_fn` macro.

## Integration Points
Included by `strlen.S` for `__OPTIMIZE_SIZE__` or `PREFER_SIZE_OVER_SPEED` Thumb-1 cases. It supplies the public libc `strlen` symbol.

## Risks
Behavior is straightforward, but very long strings can wrap the register-sized count as in normal `size_t` overflow territory. Architecture attributes must remain compatible with ARMv6-M selection comments.

## Test/Build Signals
Build under Thumb-1 size configurations. Runtime tests should include empty strings, one-byte strings, and longer strings to confirm the post-increment subtraction.
