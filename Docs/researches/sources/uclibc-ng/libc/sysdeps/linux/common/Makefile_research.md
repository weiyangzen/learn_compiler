# Research: sources/uclibc-ng/libc/sysdeps/linux/common/Makefile

## Purpose
Top-level make fragment for the Linux common sysdeps directory that plugs the directory into uClibc-ng build recursion.

## Important APIs/Data Structures
It sets the make context for this directory and includes the generated/central rules used by the broader build system rather than exporting C APIs.

## Control Flow
The file is evaluated by make, establishes directory variables through the surrounding build system, and delegates detailed source selection to `Makefile.in`.

## Dependencies
Depends on the top-level uClibc make infrastructure and the adjacent `Makefile.in` for most conditional source logic.

## Integration Points
Acts as the entry point that lets `libc/sysdeps/linux/common` contribute objects to `libc-y`, nonshared objects, and cleanup targets.

## Risks
Small include or variable mistakes can cause the entire common syscall layer to disappear from the build or be evaluated in the wrong directory context.

## Test/Build Signals
A configured uClibc-ng build should show common sysdeps objects being generated; `make clean` should also reach this directory.

