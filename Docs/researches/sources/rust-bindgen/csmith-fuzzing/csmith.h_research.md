# Research: sources/rust-bindgen/csmith-fuzzing/csmith.h

## Purpose
This header provides the small set of fixed-width integer definitions needed by Csmith-generated inputs without depending on Csmith's full minimal header.

## Important APIs/data structures
It defines `int8_t`, `uint8_t`, `int16_t`, `uint16_t`, `int32_t`, `uint32_t`, `int64_t`, and `uint64_t` as C preprocessor macros mapped to primitive C types.

## Control flow
There is no runtime control flow. The preprocessor expands these names when bindgen or Clang processes fuzz-generated headers.

## Dependencies
It depends only on standard C primitive type spellings and is intentionally self-contained.

## Integration points
`driver.py` appends the csmith-fuzzing directory as an include path for bindgen, allowing generated Csmith programs to resolve the integer aliases.

## Risks
The macros are textual substitutions, not typedefs, so they may behave differently in contexts that depend on type identity or diagnostics. Type widths are platform assumptions aligned with typical Csmith usage.

## Test/build signals
Signals are successful preprocessing and bindgen execution for Csmith-generated headers.
