# Research: sources/rust/library/core/src/num/imp/fmt.rs

## Purpose

`fmt.rs` defines shared low-level formatting pieces used by numeric formatting code. It represents formatted output as a sign plus a compact list of copy, zero-fill, and small-number parts that can be written into a caller buffer.

## Important APIs and Data Structures

- `Part<'a>` variants are `Zero(usize)`, `Num(u16)`, and `Copy(&'a [u8])`.
- `Part::len` computes the byte length of a part.
- `Part::write` writes one part into an output byte slice.
- `Formatted<'a> { sign, parts }` carries the complete staged result.
- `Formatted::len` and `Formatted::write` measure and write full formatted output.

## Control Flow

Length computation sums the sign and part lengths with saturation in `Formatted::len`. Writing copies the sign first, then iterates each part and delegates to `Part::write`. `Part::Num` writes digits backward; `Part::Zero` fills bytes with ASCII zero; `Part::Copy` copies literal slices.

## Dependencies

The file is standalone aside from primitive methods such as `checked_ilog10`. It is imported by `flt2dec/mod.rs` and likely other numeric formatting code outside this work item.

## Integration Points

`flt2dec` formatting functions build `Formatted` values from digit-generation results. Higher-level formatters can call `len` for sizing and `write` for final byte emission without materializing intermediate strings.

## Risks

`Part::write` returns `None` on insufficient buffer but may leave partial writes, so callers must not rely on output content after failure. `Part::Num` is limited to `u16`, matching exponent formatting needs. Saturating length is important on small pointer-width targets.

## Test and Build Signals

Signals include formatting tests that assemble `Formatted` from flt2dec, direct tests for zero padding, exponent number writing, buffer-too-small behavior, and length saturation on constrained targets.
