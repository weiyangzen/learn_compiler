# Research: sources/newlib-cygwin/libgloss/mips/boot/init_cp0.S

## Purpose
Runtime CP0 initialization for MIPS boot.

## Important APIs/Data Structures
Exports `__init_cp0`. Uses CP0 `Status`, `Config1`, `WatchHi/WatchLo`, `Cause`, and `Compare` registers.

## Control Flow
Sets `Status` to `SR_ERL | SR_BEV`, detects watch-register support, clears/disables each implemented watch register in sequence, clears `Cause`, clears timer interrupt via `Compare`, and returns.

## Dependencies
Depends on MIPS CP0 register definitions and `ext` instruction support from the selected ISA.

## Integration Points
Early boot routine before normal exception vectors and user code entry.

## Risks
Incorrect watch-register probing can access unavailable select registers. Status setup affects exception location and privilege mode.

## Test/Build Signals
Boot should start with no pending watch/timer exceptions and expected BEV/ERL state.
