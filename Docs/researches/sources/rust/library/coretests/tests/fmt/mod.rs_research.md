# Research: sources/rust/library/coretests/tests/fmt/mod.rs

## Purpose

Coordinates formatting tests and directly tests formatter lifetimes, flags, pointer formats, default writer methods, capacity estimation, padding reset behavior, and formatting options.

## Important APIs and Data Structures

Important modules are `builders`, `float`, and `num`. Local tests use `fmt::Write`, pointer formatting, raw pointer `Debug`, `Arguments::estimated_capacity`, `Formatter` behavior, `MaybeUninit` formatting, and `FormattingOptions` APIs.

## Control Flow

The file loads child modules, then runs focused tests for lifetime handling in formatting arguments, flag formatting syntax, data pointer output, mutable-reference debug output, default `write_char`/`write_fmt`, capacity estimates, integral padding reset, and formatting options construction/flags.

## Dependencies

Depends on core/std formatting APIs and child modules under `tests/fmt`.

## Integration Points

Included in the coretests test tree as the formatting test aggregation module.

## Risks

Pointer-format tests cannot assert every address exactly, so they focus on shape and relationship. Deprecated formatting option flags are intentionally covered with an allow attribute.

## Test and Build Signals

Test signal is passing local fmt tests plus child `builders`, `float`, and `num` module tests.
