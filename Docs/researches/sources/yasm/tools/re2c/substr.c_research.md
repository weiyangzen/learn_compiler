# Research: sources/yasm/tools/re2c/substr.c

## Purpose
`substr.c` implements output, comparison, copying, move-copying, and deletion helpers for `SubStr`/`Str` values used throughout the re2c parser.

## Important APIs/Data Structures
- `SubStr_out()` writes a string slice and increments global `oline` for embedded newlines.
- `SubStr_eq()` compares length and bytes.
- `Str_init()`/`Str_new()` deep-copy a slice.
- `Str_copy()`/`Str_new_copy()` transfer ownership from one `Str` to another.
- `Str_new_empty()` creates an empty owned string wrapper.
- `Str_delete()` frees string storage and poisons fields before freeing the wrapper.

## Control Flow
Most functions are direct memory operations. The ownership-transfer functions null out the source to prevent double ownership.

## Dependencies
It depends on `substr.h`, C `string.h`, and `globals.h` for the output line counter.

## Integration Points
Symbols and tokens use `Str`/`SubStr` for names and action code. `code.c` calls `SubStr_out()` when emitting user rule bodies.

## Risks
`Str_destroy()` is declared in the header but not implemented here. Deep copies allocate exactly `len` bytes with no NUL terminator, which is correct for slices but unsafe if later treated as C strings. Allocation failures are unchecked.

## Test/Build Signals
Tests should compare equal and unequal slices, emit multiline action code and verify line accounting, and exercise ownership transfer without double-free under a memory checker.
