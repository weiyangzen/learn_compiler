# Research: sources/newlib-cygwin/newlib/libc/include/devctl.h

## Purpose
This header declares the POSIX `posix_devctl` device-control interface and RTEMS-specific FACE `SOCKCLOSE` command.

## Important APIs/data structures
It declares `int posix_devctl(int fd, int dcmd, void *restrict dev_data_ptr, size_t nbyte, int *restrict dev_info_ptr)`. On RTEMS it includes `sys/ioccom.h` and defines `SOCKCLOSE` as `_IO('D', 1)`.

## Control flow
There is no header runtime flow. Compile-time branches add RTEMS-specific command definitions.

## Dependencies
It includes `sys/cdefs.h` and conditionally `sys/ioccom.h`; it relies on `size_t` being visible through included system headers or prior includes.

## Integration points
Device drivers or POSIX compatibility layers implement `posix_devctl`. RTEMS consumers use the `SOCKCLOSE` command for FACE conformance.

## Risks
Command values are target-specific. Portable code must not assume `SOCKCLOSE` exists outside RTEMS.

## Test/build signals
Build tests should cover RTEMS and non-RTEMS targets. Runtime tests belong to target device-control implementations.
