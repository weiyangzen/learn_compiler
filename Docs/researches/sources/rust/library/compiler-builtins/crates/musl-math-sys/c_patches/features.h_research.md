# Research: sources/rust/library/compiler-builtins/crates/musl-math-sys/c_patches/features.h

## Purpose

This header overrides musl's internal `features.h` during the custom math build to redefine attributes and weak alias behavior in a portable way.

## Important APIs/Data Structures

It defines stringify helpers, includes the real musl root `features.h` through `ROOT_INCLUDE_FEATURES`, defines `weak` and `hidden`, and customizes `weak_alias`.

## Control Flow

The compiler include order makes this file shadow musl's `src/include/features.h`. For Apple, `weak_alias` expands to nothing and concrete wrappers from `alias.c` are used. Elsewhere it declares a weak alias to the prefixed `musl_` target.

## Dependencies

Dependencies are the `ROOT_INCLUDE_FEATURES` macro provided by `build.rs`, compiler support for GNU-style attributes, and platform macros.

## Integration Points

It is part of the musl build compatibility layer and directly affects whether alias symbols link and validate correctly.

## Risks

Weak alias behavior is compiler- and object-format-sensitive. A wrong macro expansion can create unprefixed aliases, missing aliases, or duplicate aliases.

## Test/Build Signals

Build validation in `build.rs` checks defined symbols for the `musl_` prefix; platform builds that exercise weak aliases are the best signal.
