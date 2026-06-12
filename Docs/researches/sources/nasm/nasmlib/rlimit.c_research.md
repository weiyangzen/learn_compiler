# Research: sources/nasm/nasmlib/rlimit.c

## Purpose
Reports the process stack-size limit when the platform exposes `getrlimit(RLIMIT_STACK)`, otherwise returns unlimited/unknown.

## Important APIs/Data Structures
Exports `nasm_get_stack_size_limit(void)`, returning `size_t` or `SIZE_MAX` for unlimited/unknown.

## Control Flow
On supported platforms, calls `getrlimit`, normalizes saved-limit sentinel values, rejects infinity or values not representable in `size_t`, and returns the current limit. Unsupported builds return `SIZE_MAX`.

## Dependencies
Depends on `compiler.h`, `nasmlib.h`, optional `sys/resource.h`, `HAVE_GETRLIMIT`, and `RLIMIT_STACK`.

## Integration Points
Can be used by parser/evaluator recursion safeguards or diagnostics that need a conservative stack budget.

## Risks
`SIZE_MAX` conflates unsupported, unlimited, and error cases. Stack limits can change after startup if the process modifies rlimits.

## Test/Build Signals
Platform tests should compare against `ulimit -s`/`getrlimit` where available and verify fallback compilation without resource headers.
