# Research: sources/newlib-cygwin/libgloss/or1k/include/or1k-asm.h

## Purpose
Defines OR1K assembly portability macros for delay-slot, no-delay, and compatibility modes.

## Important APIs/Data Structures
Provides `OR1K_INST`, `OR1K_DELAYED`, `OR1K_DELAYED_NOP`, and `LOAD_SYMBOL_2_GPR`.

## Control Flow
Preprocessor flow selects behavior based on exactly one of `__OR1K_NODELAY__`, `__OR1K_DELAY__`, or `__OR1K_DELAY_COMPAT__`. No-delay mode emits `.nodelay`; delay modes reorder or pad branch/jump sequences.

## Dependencies
Depends on assembler preprocessing and target compile flags selecting an OR1K branch-delay model.

## Integration Points
Used by nearly every OR1K assembly source, including startup, cache, exception, interrupt, MMU, board, sync, and output routines.

## Risks
If no delay-mode macro is defined, assembly fails. Incorrect mode selection changes instruction ordering around branches and can break startup or exception return.

## Test/Build Signals
Build all OR1K assembly sources under each supported delay configuration and inspect generated objects for expected branch delay handling.
