# Research: sources/rust/library/core/src/fmt/mod.rs

## Purpose

This file is the core formatting implementation. It defines formatting traits, formatter state, precompiled `format_args!` representation, the central `write` interpreter, padding helpers, public `Formatter` APIs, and many primitive `Debug`, `Display`, and `Pointer` implementations.

## Important APIs and Data Structures

- `Alignment`, `Sign`, and `DebugAsHex` model format options.
- `FormattingOptions` stores fill, alignment, flags, width, and precision in a compact `flags: u32` plus `u16` width and precision fields.
- `Formatter<'a>` pairs `FormattingOptions` with a `dyn Write` buffer.
- `Arguments<'a>` is the compiler-generated precompiled format representation, encoded either as a static string or as a bytecode template plus runtime arguments.
- `Write` is the Unicode text sink trait used by formatting.
- Formatting traits include `Debug`, `Display`, `Octal`, `Binary`, `LowerHex`, `UpperHex`, `Pointer`, `LowerExp`, and `UpperExp`.
- `write(output, fmt)` interprets `Arguments` and invokes the correct argument formatting function.
- Padding helpers include `pad_integral`, `pad`, `padding`, `pad_formatted_parts`, and `write_formatted_parts`.

## Control Flow

`Write::write_fmt` and `Formatter::write_fmt` first check whether `Arguments` is a statically known string and write it directly when possible. Otherwise they delegate to `write`.

`Arguments` has two encodings. Static strings store the string pointer in `template` and encode the length with a low-bit tag in `args`. Placeholder format strings store a byte template and an aligned argument pointer. `Arguments::as_str` decodes the static-string form; `estimated_capacity` scans the template to count literal bytes.

`write` loops over the byte template. It writes literal pieces, handles the common default-placeholder byte `0xC0`, or decodes custom placeholder flags, width, precision, dynamic width/precision argument indices, and explicit argument indices. It then constructs a `Formatter` with the decoded options and calls the selected `rt::Argument` formatter.

`Formatter` methods expose flags and construct debug builders. Padding first writes left padding according to alignment and returns a `PostPadding` that callers must write after the formatted value. Integral and numeric-part padding preserve sign-aware zero-padding by temporarily mutating options and restoring them afterward.

The bottom of the file implements references, never type, bool, string and char escaping, pointer formatting, tuple/slice debug formatting, and debug impls for core cell types.

## Dependencies

The module depends on local submodules `builders`, `float` or `nofloat`, `num`, `num_buffer`, and `rt`. It also uses `crate::cell`, `crate::char::EscapeDebugExtArgs`, `crate::hint::assert_unchecked`, `crate::marker::{PhantomData, PointeeSized}`, `crate::num::imp::fmt as numfmt`, `crate::ptr::NonNull`, and standard core facilities such as `iter`, `mem`, `result`, and `str`.

## Integration Points

This is the implementation target for compiler-expanded `format_args!`, `write!`, and formatting trait dispatch. Comments state that the `FormattingOptions` bit layout and template bytecode must match compiler lowering in `compiler/rustc_ast_lowering/src/format.rs`. It re-exports debug builders and `from_fn`, and primitive formatting impls are used throughout `core`, `alloc`, and `std`.

## Risks

The bytecode interpreter is unsafe by design because it trusts compiler-generated templates and argument arrays. Any mismatch with compiler lowering can cause incorrect formatting or memory unsafety. Width and precision are stored as `u16`, so dynamic widths must be lowered accordingly and decoded with `as_u16().unwrap_unchecked()`. Padding and option mutation must restore original options on all paths. Pointer formatting must avoid invalid assumptions about metadata and provenance, especially for wide pointers.

## Test and Build Signals

The file itself notes that most tests live in `coretests/tests/fmt/` and `alloctests/tests/fmt.rs`. Key signals include format macro tests for literal fast paths, dynamic width/precision, alignment, precision truncation by character boundary, sign-aware zero padding, pretty debug builders, pointer formatting, string and char escapes, and custom `Write` sinks returning `fmt::Error`.
