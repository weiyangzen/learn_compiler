# Research: sources/newlib-cygwin/libgloss/tic6x/crt0.S

## Purpose
TI C6x runtime entry point. It initializes the stack and DSBT base, calls `_init`, invokes `main`, then branches to `exit`.

## Important APIs/Data Structures
- Assembly/global labels: `_start`.

## Control Flow
`_start` loads and aligns `_STACK_START`, initializes the DSBT base when enabled, calls `_init`, calls `main`, then branches to `exit`.

## Dependencies
- Depends on TI C6x linker-provided symbols and ABI conventions for stack, heap, DSBT, and process-id stubs.

## Integration Points
- Integrated by the TI C6x libgloss build as startup or minimal syscall support for target executables.

## Risks
- Correctness depends on linker-script symbols and TI C6x ABI startup expectations; missing heap/stack symbols or DSBT configuration will fail at link or early runtime.
- The file has no local unit-test harness in the source itself; validation is through target build/link and runtime smoke tests.

## Test/Build Signals
- Build signal: TI C6x libgloss make include/startup assembly compiles with target assembler and linker scripts defining stack/heap symbols; runtime signal is reaching `main` and simple syscall behavior.
