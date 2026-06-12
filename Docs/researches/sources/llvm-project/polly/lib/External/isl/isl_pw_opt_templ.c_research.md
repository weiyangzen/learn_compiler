# Research: sources/llvm-project/polly/lib/External/isl/isl_pw_opt_templ.c

## Purpose
Computes minimum or maximum values over a piecewise object.

## Important APIs and Data Structures
Defines `PW_opt`, `PW_max`, and `PW_min`. It uses piece domains, element-level optimization, and `isl_val` comparison/selection.

## Control Flow
`PW_opt` iterates over pieces, optimizes each base expression over its domain, and accumulates the best value according to the requested max/min mode. The public max/min wrappers pass the mode flag.

## Dependencies
Depends on generated piecewise traversal and element optimization APIs from the active instantiation. Local file signals: 55 lines; includes none declared directly; defines none declared directly.

## Integration Points
Exposes scalar optimization for concrete piecewise expressions used by bounds, schedules, and analysis queries.

## Risks
Empty domains, unbounded pieces, and NaN values need consistent ordering semantics. Overlapping pieces can duplicate work but should not change a true optimum.

## Test and Build Signals
Tests should cover empty objects, bounded optima, unbounded optima, and mixed pieces where the optimum is not in the first piece.
