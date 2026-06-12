# Research: sources/uclibc-ng/libc/misc/getloadavg/getloadavg.c

## Purpose
`getloadavg.c` implements `getloadavg` using the Linux `sysinfo` load averages imported from musl-style code.

## Important APIs/Data Structures
- `int getloadavg(double *a, int n)` is the sole public API.
- `struct sysinfo si` provides fixed-point load values in `si.loads[0..2]`.
- `SI_LOAD_SHIFT` converts kernel fixed-point values to doubles.
- The function clamps requested samples to three.

## Control Flow
If `n <= 0`, the function returns `0` for `n == 0` or `-1` for negative requests. Otherwise it calls `sysinfo`, limits `n` to three, converts each load slot by `1.0/(1<<SI_LOAD_SHIFT)`, stores results in the caller buffer, and returns the number of samples written.

## Dependencies
- `<sys/sysinfo.h> for sysinfo`, `struct sysinfo`, `and SI_LOAD_SHIFT`.
- `<stdlib.h>` and `_GNU_SOURCE` feature exposure.
- The Linux kernel `sysinfo` system call behavior.

## Integration Points
- Supplies the BSD/GNU `getloadavg` convenience API in libc.
- Builds unconditionally through the getloadavg make rules.
- Used by monitoring tools and shells that want 1, 5, and 15 minute load averages.

## Risks
- The return value of `sysinfo(&si)` is ignored, so syscall failure would leave results based on whatever `si` contains.
- The implementation assumes exactly three kernel load slots.
- Callers must provide a buffer large enough for the clamped `n` values.
- Negative `n` returns `-1` without setting errno in this implementation.

## Test/Build Signals
- Build should produce `getloadavg.o` without feature gates.
- Tests should verify `n` values below zero, zero, one, three, and greater than three.
- Runtime tests can compare returned sample count and nonnegative finite doubles against `/proc/loadavg` within broad tolerance.
