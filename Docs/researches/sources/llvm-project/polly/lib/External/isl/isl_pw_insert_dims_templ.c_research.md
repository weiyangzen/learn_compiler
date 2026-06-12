# Research: sources/llvm-project/polly/lib/External/isl/isl_pw_insert_dims_templ.c

## Purpose
Adds or inserts dimensions into a piecewise object's domain or parameter space.

## Important APIs and Data Structures
Generates `PW_insert_dims` and `PW_add_dims`. It uses `isl_dim_type`, piecewise space manipulation, per-piece domain insertion, and element dimension insertion when needed.

## Control Flow
`insert_dims` copy-on-writes the object, updates the global space, then loops over each piece to insert dimensions consistently in the domain/base data. `add_dims` computes the insertion point as the current dimension count.

## Dependencies
Depends on the main piecewise template helpers and ISL space/set dimension APIs supplied by includers. Local file signals: 57 lines; includes none declared directly; defines none declared directly.

## Integration Points
Used by concrete piecewise APIs that need to widen domains, append parameters, or prepare objects for alignment.

## Risks
Parameter versus domain dimension insertion has different semantics. All pieces must be updated together to avoid a mismatched object space.

## Test and Build Signals
Tests should insert at beginning, middle, and end for parameters and domain dimensions, including empty piecewise objects.
