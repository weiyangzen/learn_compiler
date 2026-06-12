# Research: sources/llvm-project/polly/lib/External/isl/isl_deprecated.c

## Purpose

`isl_deprecated.c` preserves deprecated constraint allocation entry points by forwarding them to their replacement APIs. It keeps source compatibility for older callers that still use the historical function names.

## Important APIs and Data Structures

- Deprecated wrappers: `isl_equality_alloc()` and `isl_inequality_alloc()`.
- Replacement APIs: `isl_constraint_alloc_equality()` and `isl_constraint_alloc_inequality()`.
- Data structures: `isl_constraint` and `isl_local_space`.

## Control Flow

Each wrapper immediately returns the result of the replacement allocation function, consuming the input `isl_local_space` exactly as the replacement API would.

## Dependencies

The file depends only on `<isl/constraint.h>` for the public constraint allocation declarations and ownership annotations.

## Integration Points

The wrappers integrate old user code with the current ISL constraint API without changing behavior. They are likely compiled into the library for compatibility rather than used internally by newer code.

## Risks

The main risk is semantic drift if replacement allocation behavior changes while callers still expect deprecated names to behave identically. Since the wrappers transfer ownership, misuse by old callers still has the same memory-management consequences as the new APIs.

## Test and Build Signals

Build signals include exported-symbol compatibility for deprecated names. Runtime signals include old callers successfully allocating equality and inequality constraints with the same ownership and error behavior as the replacement APIs.
