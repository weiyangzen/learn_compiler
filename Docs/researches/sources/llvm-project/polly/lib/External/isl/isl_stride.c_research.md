# Research: sources/llvm-project/polly/lib/External/isl/isl_stride.c

## Purpose
This file detects stride information implied by set or map constraints. A stride describes values of a dimension as an affine offset plus a multiple of an integer stride.

## Important APIs and Data Structures
`struct isl_stride_info` stores an `isl_val *stride` and `isl_aff *offset`. Public APIs include allocation/copy/free/context accessors, `isl_stride_info_get_stride`, `isl_stride_info_get_offset`, `isl_set_get_stride_info`, `isl_set_get_stride`, and `isl_map_get_range_stride_info`. Internal `struct isl_detect_stride_data` tracks target dimension, whether an offset is wanted, whether a stride was found, and accumulated stride/offset.

## Control Flow
`set_detect_stride` computes the affine hull of a set and visits its constraints. `detect_stride` only uses equality constraints involving the target dimension, computes the gcd of div coefficients and the target coefficient, and derives a non-trivial stride and affine offset when possible. `set_stride` accumulates multiple stride facts by combining them with extended gcd arithmetic into an lcm stride and compatible offset. If no stride is found, the default is stride one and zero offset. Map range stride detection projects to the selected output dimension, wraps the map as a set, then converts the offset back to the original domain shape.

## Dependencies
The file includes `isl/val.h`, `isl_map_private.h`, `isl_aff_private.h`, `isl/constraint.h`, and `isl/set.h`. It uses constraint coefficient queries, affine hull computation, affine scaling/addition/removal of unused divs, value gcd/extended-gcd operations, and map projection/wrapping.

## Integration Points
Stride info is used by clients that need modular structure of set dimensions or map outputs, such as code generation, simplification, and analysis of iteration domains. The map API adapts the set-based detector for output dimensions.

## Risks
Stride detection is conservative and relies on affine hull equalities; non-hull or inequality-only modular facts may be missed. Offset combination is mathematically delicate and depends on valid extended-gcd results. If `want_offset` is false, offset expressions are deliberately discarded, so callers needing offsets must use `isl_set_get_stride_info`.

## Test/Build Signals
Build success requires private map/aff headers and public constraint APIs. Behavioral tests should include unconstrained dimensions, direct equalities with divs, multiple compatible stride constraints, stride-one defaults, and map range projections.
