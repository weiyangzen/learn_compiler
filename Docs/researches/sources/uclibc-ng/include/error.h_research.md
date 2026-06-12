# Research: sources/uclibc-ng/include/error.h

## Purpose
`error.h` declares GNU-style diagnostic helpers that print formatted messages, append optional error text, count messages, and optionally terminate.

## Important APIs/data structures
The APIs are `error(status`, `errnum`, `format`, `...) and error_at_line(status`, `errnum`, `fname`, `lineno`, `format`, `...). The global hooks/state are error_print_progname`, `error_message_count`, `and error_one_per_line`. Format attributes specify the correct printf argument positions.

## Control flow
The header describes behavior rather than implementing it. A caller passes a nonzero `errnum` to append `strerror(errnum)`. A nonzero `status` means the function terminates with that exit status. `error_at_line` adds filename and line context and participates in the `error_one_per_line` suppression policy.

## Dependencies
It depends on `<features.h>` for C/C++ declaration wrappers and compiler attributes. The implementation depends on stdio, strerror/errno conventions, and process termination facilities, though those are not included here.

## Integration points
GNU-compatible command-line programs use this API for diagnostics. It overlaps conceptually with `err.h` but takes an explicit error number instead of implicitly using current `errno`.

## Risks
The globals are part of the ABI and may be mutated by callers. Implementations must avoid races in threaded programs or document inherited behavior. Format attribute positions must stay aligned with the prototypes.

## Test/build signals
Compile tests should validate format warnings for both functions. Runtime tests should verify message counting, custom `error_print_progname`, one-per-line suppression, explicit `errnum` formatting, and nonzero-status exit behavior in a child process.
