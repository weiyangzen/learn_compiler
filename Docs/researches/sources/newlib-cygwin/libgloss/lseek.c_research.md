# Research: sources/newlib-cygwin/libgloss/lseek.c

## Purpose
Provides the root seek-position wrapper, matching newlib's expected exported symbol while translating to that target's monitor, trap, or fallback behavior. Shared libgloss glue and fallback syscall files used by multiple bare-metal target ports.

## Important APIs/Data Structures
Primary functions/entry labels: `lseek`. Includes: `sys/types.h`, `errno.h`, `glue.h`.

## Control Flow
Control flow is intentionally narrow: the exported libc syscall symbol is entered, applies target-specific constants or minimal validation, invokes the monitor/trap/fallback behavior, and returns the target ABI result.

## Dependencies
Depends on common newlib headers, linker-provided `_end`, and target-supplied primitives such as `_exit`, `outbyte`, or `print`. Direct includes in this file are `sys/types.h`, `errno.h`, `glue.h`.

## Integration Points
Included or compiled by target subdirectories that reuse the generic libgloss glue functions. This file specifically satisfies the newlib `lseek` syscall surface for that target or fallback library.

## Risks
Main risk is semantic drift from the target monitor ABI or from newlib expectations for return values and exported symbol names.

## Test/Build Signals
No standalone test is embedded; evidence is successful target-library build plus target/simulator runtime smoke coverage for the exported symbol.
