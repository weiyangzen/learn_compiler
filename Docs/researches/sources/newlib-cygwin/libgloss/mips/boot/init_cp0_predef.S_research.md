# Research: sources/newlib-cygwin/libgloss/mips/boot/init_cp0_predef.S

## Purpose
Predefined-constant CP0 initialization for MIPS boot.

## Important APIs/Data Structures
Exports `__init_cp0`. Uses `C0_CONFIG1_VALUE` and optional `C0_WATCHHI*_VALUE` constants from `predef.h`.

## Control Flow
Sets `Status` to `SR_BEV | SR_ERL`, clears watch registers based on compile-time watch-chain bits, clears `Cause`, clears `Compare`, and returns.

## Dependencies
Depends on `predef.h`, CP0 definitions, and required watch constants when watch chaining indicates additional registers.

## Integration Points
Used when boot code is generated for a known MIPS core configuration.

## Risks
Compile-time watch constants must be complete. Stale predefs can skip implemented watch registers or access invalid ones.

## Test/Build Signals
Compilation should fail if required watch constants are missing; boot should clear pending watch and timer state.
