# Research: sources/rust/library/test/src/term/terminfo/parm.rs

## Purpose
Expands terminfo parameterized string capabilities such as `setaf`.

## Important APIs/data structures
`Param` currently supports numeric parameters. `Variables` stores static A-Z and dynamic a-z variable slots. Internal state machines include `States`, `FormatState`, `Flags`, and `FormatOp`.

## Control flow
`expand` scans bytes, switches between percent-command states, maintains a parameter stack, supports arithmetic, comparisons, logical operators, `%i`, variables, constants, conditionals, and printf-like numeric formatting. `format` applies precision, width, alternate, left, sign, and space flags.

## Dependencies
Depends only on standard iteration utilities and its tests.

## Integration points
Used by `TerminfoTerminal::fg`, `reset`, and `apply_cap` to turn terminfo byte templates into terminal escape bytes.

## Risks
The state machine is sensitive to malformed capabilities. Division/modulo by zero is not separately guarded. Stack underflow produces errors.

## Test/build signals
`parm/tests.rs` exercises basic expansion, `%i`, failure cases, comparisons, conditionals, and formatting.
