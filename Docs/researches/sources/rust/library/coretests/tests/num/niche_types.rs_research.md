# Research: sources/rust/library/coretests/tests/num/niche_types.rs

## Purpose
This file tests `core::num::NonZero` behavior for `char`, especially construction around the zero niche and valid extremes.

## Important APIs/Data Structures
The central API is `NonZero::<char>::new`. Test values are `0 as char`, `1 as char`, and `char::MAX`.

## Control Flow
`test_new_from_zero_is_none` asserts that the zero character maps to `None`. `test_new_from_extreme_is_some` asserts that nonzero low and high valid `char` values produce `Some`.

## Dependencies
It depends only on `core::num::NonZero` and valid `char` constants/casts.

## Integration Points
The file is included by the numeric module and covers niche optimization semantics that differ from ordinary integer `NonZero` tests.

## Risks
The risk is representational: `NonZero<char>` relies on the language's valid scalar-value model and `char` niche handling. Incorrect zero handling could create invalid niche assumptions in optimized `Option<NonZero<char>>` layouts.

## Test/Build Signals
Passing tests confirm construction rejects zero and accepts valid nonzero boundary values.
