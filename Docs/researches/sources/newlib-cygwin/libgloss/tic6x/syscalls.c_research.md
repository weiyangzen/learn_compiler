# Research: sources/newlib-cygwin/libgloss/tic6x/syscalls.c

## Purpose

This file implements TI C6x semihosted file, time, and process stubs using the Code Composer-style CIO buffer protocol. It lets hosted calls such as `open`, `read`, `write`, `lseek`, `unlink`, `rename`, `gettimeofday`, `clock`, `isatty`, and `fstat` communicate with a debugger or simulator.

## Important APIs/Data Structures

- `_CIOBUF_` is a packed global buffer placed in the `.cio` section.
- `_DTOPEN`, `_DTCLOSE`, `_DTREAD`, `_DTWRITE`, `_DTLSEEK`, `_DTUNLINK`, `_DTRENAME`, `_DTGETTIME`, and `_DTGETCLK` are CIO command bytes.
- Packed `cio_*_to_host` and `cio_*_from_host` structures define command-specific payload layouts.
- `SWAPSHORT` and `SWAPINT` adapt protocol fields for big-endian targets.
- `do_semi_call`, `semi_call_wrapper`, and `semi_call_wrapper2` prepare the buffer and expose the `C$$IO$$` debugger rendezvous label.

## Control Flow

Each public syscall writes fixed parameters and optional path/data bytes into `_CIOBUF_`, triggers `do_semi_call()`, and then reads the reply from the same buffer. `open` maintains a suggested descriptor counter, `read` and `write` clamp transfers to `BUFSIZ`, `gettimeofday` asks the host for seconds and zeroes timezone data, and `_exit` emits the `C$$EXIT` rendezvous without returning meaningful status.

## Dependencies

The file uses standard C headers for `stdio`, `string`, `time`, `sys/time`, `sys/stat`, and `errno`. It depends on the linker preserving the `.cio` section and on a C6x simulator/debugger recognizing the `C$$IO$$` and `C$$EXIT` labels.

## Integration Points

It is a target libgloss syscall layer for C6x programs that need host-backed I/O. Newlib and user code bind directly to the non-underscored POSIX names exported here.

## Risks

The CIO buffer is global and fixed-size, so calls are not reentrant and large transfers are truncated. `open` returns the local suggested descriptor rather than the host descriptor, which is a protocol assumption. Endianness conversion must match the debugger protocol, and `_exit` cannot propagate the status code.

## Test/Build Signals

Build validation should confirm the `.cio` section and rendezvous labels survive assembly/linking. Runtime signals include successful host file operations under the debugger, correct CR-free binary transfer through `read`/`write`, and correct clock/time values from the semihosting provider.
