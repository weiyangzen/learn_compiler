# Research: sources/valgrind/memcheck/tests/linux/rfcomm.c

## Purpose
Exercises Memcheck handling for Linux Bluetooth RFCOMM socket addresses passed to `bind(2)`, especially when parts of the address structure are intentionally marked undefined.

## Important APIs/data structures
Defines local Bluetooth-compatible `vui_bdaddr_t` and `struct vui_sockaddr_rc` so the test does not require system Bluetooth headers. Uses `socket`, `bind`, and `VALGRIND_MAKE_MEM_UNDEFINED`.

## Control flow
The program opens an RFCOMM stream socket and exits early if unsupported. It initializes an address, marks it undefined, then calls `bind` repeatedly while restoring fields one by one: fully undefined, unknown family, initialized family only, initialized address without channel, and finally fully initialized.

## Dependencies
Depends on Linux socket support for `AF_BLUETOOTH`/RFCOMM and on Valgrind's Memcheck client request header at `../../memcheck.h`.

## Integration points
Integrates with Memcheck syscall wrapper validation for `bind` and address-family-specific socket structures.

## Risks
Systems without Bluetooth RFCOMM support return early, so the interesting warning path is skipped. Kernel or libc struct layout differences are avoided by local definitions but could still differ from kernel expectations.

## Test/build signals
Expected useful output is Memcheck diagnostics for undefined socket address fields; a plain exit code of `1` means RFCOMM was unavailable rather than a test assertion failure.
