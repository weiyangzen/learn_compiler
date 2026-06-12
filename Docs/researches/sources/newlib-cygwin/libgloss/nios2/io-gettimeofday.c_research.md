# Research: sources/newlib-cygwin/libgloss/nios2/io-gettimeofday.c

## Purpose
Provides `gettimeofday` for Nios II, forwarding to GDB semihosting when hosted and returning `ENOSYS` otherwise.

## Important APIs/Data Structures
Exports `int gettimeofday(struct timeval *tv, void *tzvp)`. Uses `gdb_parambuf_t`, local `struct gdb_timeval`, `HOSTED_GETTIMEOFDAY`, and `__hosted_from_gdb_timeval`.

## Control Flow
If `tv` is null, it returns success without doing work. If a timezone pointer is supplied, it rejects the call with `EINVAL`. Hosted execution passes a pointer to a temporary GDB timeval through `__io_hosted`, converts the result, maps errno, and returns the semihosted status.

## Dependencies
Depends on the local `io.h` HOSTED gate, C library headers for the exposed syscall shape, and the board-provided `__io_hosted` trap primitive when hosted semihosting is enabled.

## Integration Points
Feeds `io-time.c`, because `time()` calls `gettimeofday`. It also supplies the normal newlib time-of-day hook for applications linked with this libgloss variant.

## Risks
The function copies from `gtv` even if the semihosting call failed, so callers must honor the returned status. Timezone support is deliberately rejected.

## Test/Build Signals
Build coverage should compile this file in both `HOSTED` and non-`HOSTED` configurations. Runtime smoke tests need a GDB/QEMU semihosting agent for the hosted path and should check errno/result propagation for success and failure cases.
