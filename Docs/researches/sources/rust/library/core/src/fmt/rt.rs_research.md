# Research: sources/rust/library/core/src/fmt/rt.rs

## Purpose

`rt.rs` defines compiler-facing runtime structures used by `format_args!` lowering. It canonicalizes formatting arguments into a compact internal representation that can hold either a placeholder formatter/value pair or a dynamic count.

## Important APIs and Data Structures

- `ArgumentType<'a>` has `Placeholder { value, formatter, _lifetime }` and `Count(u16)` variants.
- `Argument<'a>` is the `#[lang = "format_argument"]` wrapper consumed by formatting internals.
- `argument_new!` builds typed placeholder arguments and handles CFI/KCFI-safe formatter calls.
- Constructor methods include `new_display`, `new_debug`, `new_octal`, `new_lower_hex`, `new_upper_hex`, `new_pointer`, `new_binary`, `new_lower_exp`, and `new_upper_exp`.
- `Argument::from_usize` builds count arguments for width/precision and panics above `u16::MAX`.
- `Argument::fmt` invokes a placeholder formatter, while `as_u16` extracts dynamic counts.

## Control Flow

Compiler-lowered `format_args!` creates `Argument` values. Placeholder constructors store a `NonNull<()>` pointing at the original value and a formatter function erased to a common signature. On formatting, `Argument::fmt` dispatches to the stored formatter. Count arguments bypass formatting and are read through `as_u16`.

## Dependencies

The file depends on the surrounding `fmt` module traits and `Formatter`, `crate::ptr::NonNull`, `PhantomData`, `Result`, and `crate::hint::unreachable_unchecked`. It is marked `fmt_internals` and explicitly coupled to compiler expansion of `format_args!`.

## Integration Points

This is an ABI-like contract with rustc's format lowering. The constructors are used by generated code for each formatting trait, and `fmt::Arguments` later consumes these values to drive actual formatting.

## Risks

The placeholder invariant is unsafe: `formatter` must match the concrete type behind `value`. Layout alignment is used so pointers to `Argument` have a clear low bit. CFI/KCFI code paths must preserve type correctness without changing normal code size too much. Changing signatures, layout, or count range can break compiler-generated `format_args!`.

## Test and Build Signals

Signals include compiling and running format macro tests, CFI/KCFI configurations, rustdoc examples for formatting traits, and bootstrap checks that compiler-lowered `format_args!` still links against these lang items.
