# Research: sources/newlib-cygwin/include/opcode/score-datadep.h

## Purpose
`score-datadep.h` defines a small static data-dependency rule table for the S+core assembler. It describes hazards that require bubbles or diagnostics between certain instruction/register combinations.

## Important APIs/Data Structures
`INSN_NAME_LEN` sets the name buffer length convention. `enum insn_type_for_dependency` currently distinguishes `D_mtcr` from `D_all_insn`. `struct insn_to_dependency` maps instruction names to dependency types. `struct data_dependency` records previous instruction type/register, current instruction type/register, bubble counts for score7 and score3, and whether the condition is a warning or an error.

The header defines static const tables: `insn_to_dependency_table[]` maps `"mtcr"` to `D_mtcr`, and `data_dependency_table[]` declares that writes to status register `"cr0"` before any instruction require five score7 bubbles, one score3 bubble, and warning severity.

## Control Flow
Assembler hazard logic can map a previous mnemonic to a dependency type, compare previous/current register strings against `data_dependency_table`, then insert/report the specified bubble count depending on `score7` or `score3` mode and `warn_or_error`.

## Dependencies
The header is guarded by `SCORE_DATA_DEPENDENCY_H`. It is self-contained and uses static const definitions, so each including translation unit gets private table copies.

## Integration Points
It integrates S+core assembler scheduling/hazard diagnostics with the score3/score7 architecture split and control-register dependency handling.

## Risks
The tables are static and fixed; adding hazards requires recompilation and coordinated parser support. Register names are plain strings with small fixed arrays, so spelling and normalization must match parser output. The current table is intentionally narrow and may miss hazards if consumers assume it is complete.

## Test/Build Signals
Signals include S+core assembler builds, hazard diagnostics for `mtcr cr0`, score3 versus score7 bubble count tests, and no-false-positive tests for unrelated registers/instructions.
