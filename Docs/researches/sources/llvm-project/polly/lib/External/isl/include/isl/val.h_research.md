# Research: sources/llvm-project/polly/lib/External/isl/include/isl/val.h

## Purpose

`val.h` declares isl's scalar value API for exact integer/rational values plus special NaN and infinity states, and it declares generated multi-value and list helpers. These values are used throughout isl for coefficients, bounds, dimensions, stride data, vectors, and language bindings.

## Important APIs and Data Structures

- Scalar constructors include `isl_val_zero`, `one`, `negone`, `nan`, `infty`, `neginfty`, `isl_val_int_from_si`, `isl_val_int_from_ui`, and `isl_val_int_from_chunks`.
- Lifetime and access APIs include `copy`, `free`, `get_ctx`, `get_hash`, numerator/denominator extraction, denominator-as-value extraction, double conversion, chunk export, and `set_si`.
- Arithmetic and normalization APIs include `abs`, `neg`, `inv`, `floor`, `ceil`, `trunc`, powers of two, min/max, add/sub/mul/div/mod, gcd, and extended gcd.
- Predicates and comparison APIs include sign, zero/one/negative/positive checks, integer/rational/NaN/infinity checks, comparison to signed integers, binary relation predicates, absolute equality, and divisibility.
- Serialization and containers include string parsing, printer/string/dump functions, `isl_multi_val` equality/zero/add/mod/read/print helpers, and exported value-list declarations.

## Control Flow

Callers create values from context-bound constructors, combine them through consuming arithmetic operations, inspect special states and exactness through predicates, then serialize or embed them in higher-level isl objects. Multi-value support is generated through macros and follows the same ownership convention: taken values are consumed by constructors or transforms, kept values remain owned by the caller.

## Dependencies

The header includes `isl/stdint.h`, `isl/ctx.h`, `isl/list.h`, `isl/multi.h`, `isl/printer.h`, and `isl/val_type.h`. It depends on isl scalar status types, ownership annotations, generated multi/list macros, and C `size_t`-style chunk interfaces.

## Integration Points

`isl_val` is the scalar building block for vectors, affine coefficients, constraints, scheduling metadata, and APIs such as `isl_union_map_fixed_power_val`. The `__isl_constructor` annotations on string and integer constructors are consumed by interface generators for idiomatic C++/Python construction and automatic conversion.

## Risks

Special values such as NaN and infinities require explicit predicate handling before arithmetic or conversion to native integers. `get_num_si` and `get_den_si` can truncate or fail for values outside `long` range depending on implementation behavior. Ownership mistakes are easy in chained arithmetic because most operations consume both operands. Chunk import/export must agree on chunk size and sign semantics.

## Test and Build Signals

Build signals include successful macro expansion for multi/list declarations and language binding generation. Runtime signals include exact rational arithmetic, correct floor/ceil/trunc behavior, special-value propagation, gcd/ext-gcd identities, parser/printer round trips, chunk round trips for large integers, and leak-free arithmetic chains.
