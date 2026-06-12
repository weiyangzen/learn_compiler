# Research: sources/llvm-project/polly/lib/External/isl/isl_reordering.h

## Purpose
Declares the `isl_reordering` structure and internal APIs for dimension remapping.

## Important APIs and Data Structures
The struct contains `ref`, destination `isl_space`, `src_len`, `dst_len`, and flexible `pos[1]`. Declarations cover context/space access, parameter alignment, unbind-params insertion, copy/free, and extension.

## Control Flow
No executable flow; the header documents the invariant that `pos` maps original dimensions into a destination range that may be larger after extension.

## Dependencies
Includes `isl/space.h` and references `isl_multi_id` through visible ISL declarations. Local file signals: 38 lines; includes `isl/space.h`; defines `ISL_REORDERING_H`.

## Integration Points
Shared by reordering implementation and templates that consume reorderings during alignment.

## Risks
The flexible array makes allocation-size correctness critical. Callers must observe ownership annotations on copied and extended reorderings.

## Test and Build Signals
Compilation of reordering users plus transformation tests that require parameter alignment are the main signals.
