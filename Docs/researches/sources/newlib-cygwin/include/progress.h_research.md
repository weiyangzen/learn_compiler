# Research: sources/newlib-cygwin/include/progress.h

## Purpose
Provides a compatibility interface for progress reporting macros while intentionally compiling them to no-ops in this tree.

## Important APIs/Data Structures
Defines `START_PROGRESS(STR,N)`, `PROGRESS(X)`, and `END_PROGRESS(STR)` as empty macros under `_PROGRESS_H`.

## Control Flow
There is no control flow. Call sites can leave progress hooks in code without incurring runtime behavior or requiring a progress implementation.

## Dependencies
No includes or external dependencies.

## Integration Points
Used by code imported from GCC/binutils that expects progress macros to exist. It lets shared code compile in environments where progress UI support is absent.

## Risks
Arguments to these macros are not evaluated. This is useful for no-op behavior but dangerous if a caller embeds required side effects in progress expressions.

## Test/Build Signals
Compile tests should verify code using these macros builds without additional symbols. Static review should confirm progress macro arguments are side-effect free.
