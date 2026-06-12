# Research: sources/newlib-cygwin/libgloss/v850/trap.S

## Purpose

`trap.S` implements the V850 low-level trap entry used by the C syscall wrappers.

## Important APIs/Data Structures

- Exported symbol: `___trap0`.
- Uses `trap 31` to enter the monitor.
- Tests `r10` as an error indicator and stores it into `_errno` when nonzero.
- Returns through `jmp [r31]`.

## Control Flow

Callers place the syscall number and up to three parameters according to the V850 calling convention. `___trap0` executes `trap 31`; after the monitor returns, it writes the error register to `_errno` if present and returns to the caller.

## Dependencies

It depends on the monitor's register convention and on the `_errno` storage symbol being addressable with `hi/lo` relocation.

## Integration Points

Every V850 `TRAP0` wrapper integrates through this symbol, making it the single choke point for errno propagation.

## Risks

The errno protocol assumes `r10` carries an error code and that return values are left in the expected register. Any ABI mismatch affects all syscalls.

## Test/Build Signals

Assembly and link tests should verify `___trap0` resolution. Runtime tests should force monitor errors and confirm `_errno` is updated.
