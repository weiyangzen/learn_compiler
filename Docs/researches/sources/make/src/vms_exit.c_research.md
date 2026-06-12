# Research: sources/make/src/vms_exit.c

## Purpose

`vms_exit.c` maps GNU Make/POSIX-style process exit codes to OpenVMS status values with appropriate VMS severity bits while preserving already-formed VMS status codes.

## Important APIs and Data Structures

- `vms_exit(int status)` is the sole public function in this file.
- `decc$exit(int status)` is the VMS C runtime exit primitive used to terminate the process.
- `C_FACILITY_NO`, `MAX_EXPECTED_EXIT_CODE`, `MAKE_FAILURE`, and `MAKE_TROUBLE` shape the encoded status.
- VMS severity and inhibit-message bits come from `<stsdef.h>`.

## Control Flow

`vms_exit()` normalizes `EXIT_FAILURE` to GNU Make's failure code, exits with `STS$K_SUCCESS` for zero, passes through values above `MAX_EXPECTED_EXIT_CODE` as VMS statuses with `STS$M_INHIB_MSG`, and otherwise builds a POSIX-compatible VMS status by embedding the low POSIX code and adding error severity for make failure/trouble outcomes.

## Dependencies

The file depends on `makeint.h` for GNU Make status constants and on OpenVMS status definitions from `<stsdef.h>`. It assumes the DECC runtime entry point `decc$exit()`.

## Integration Points

This is the VMS-specific replacement path for process termination. It aligns make's internal `MAKE_SUCCESS`, `MAKE_FAILURE`, and `MAKE_TROUBLE` outcomes with DCL and VMS condition handling.

## Risks

Incorrect severity encoding can make failed builds look successful to DCL command procedures or vice versa. The pass-through threshold assumes GNU Make only emits low POSIX codes; adding higher internal codes requires revisiting `MAX_EXPECTED_EXIT_CODE`. Message inhibition avoids duplicate messages but can hide useful diagnostics if applied incorrectly.

## Test and Build Signals

Signals include VMS builds linking against DECC, command procedures observing expected success/failure statuses, pass-through tests for native VMS condition codes, and regression checks for `MAKE_FAILURE` and `MAKE_TROUBLE`.
