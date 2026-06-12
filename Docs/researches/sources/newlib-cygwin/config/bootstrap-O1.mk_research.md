# Research: sources/newlib-cygwin/config/bootstrap-O1.mk

## Purpose
`bootstrap-O1.mk` is a top-level bootstrap configuration fragment that forces bootstrap compiler optimization to `-O1`.

## Important APIs/data structures
It modifies the make variable `BOOT_CFLAGS` using GNU make substitution and `filter-out -O%` to remove existing optimization flags before prepending `-O1`.

## Control flow
There is no rule flow; inclusion of the fragment immediately rewrites `BOOT_CFLAGS`. Later stage variables in `Makefile.tpl` inherit this value through `STAGE_CFLAGS` defaults.

## Dependencies
It depends on GNU make syntax, especially `:=` immediate assignment and `$(filter-out ...)`.

## Integration points
It is selected through top-level `BUILD_CONFIG` handling and included into the generated makefile to alter bootstrap stage CFLAGS.

## Risks
Only flags matching `-O%` are removed. Nonstandard optimization controls outside that pattern remain active and may interact with `-O1`.

## Test/build signals
Build logs for stage2 and later compiler invocations should show `-O1` instead of the default `-O2` or user-supplied `-O*` inside `BOOT_CFLAGS`.
