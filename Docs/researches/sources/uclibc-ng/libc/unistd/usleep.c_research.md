# Research: sources/uclibc-ng/libc/unistd/usleep.c

## Purpose

`usleep.c` implements `usleep()` for configurations that expose BSD or POSIX.1-1998 interfaces. It sleeps for a requested number of microseconds using either `nanosleep()` when realtime support is enabled or `select()` as a fallback.

## Important APIs and Data Structures

- `int usleep(__useconds_t usec)` is conditionally compiled under `__USE_BSD` or `__USE_POSIX98`.
- With `__UCLIBC_HAS_REALTIME__`, it builds a `struct timespec` and calls `nanosleep(&ts, NULL)`.
- Without realtime support, it builds a `struct timeval` and calls `select(0, NULL, NULL, NULL, &tv)`.

## Control Flow

The function splits the microsecond argument into seconds and subsecond remainder. In the realtime branch, `tv_sec receives usec / 1000000 and tv_nsec receives the remainder multiplied by 1000. It then returns the result of nanosleep() directly. In the fallback branch`, `tv_sec and tv_usec are populated similarly and the timeout-only select()` call provides the sleep.

## Dependencies

The file depends on feature macros from headers included through `<unistd.h>`, `<time.h> for struct timespec and nanosleep()`, `<sys/time.h> for struct timeval and select() timeout compatibility`, `and <sys/types.h> for __useconds_t`. Runtime behavior depends on either the kernel nanosleep path or the select syscall implementation.

## Integration Points

`usleep() is part of libc's legacy sleep API surface and integrates with applications that need subsecond delays without using nanosleep() directly. It complements sleep()`, `nanosleep()`, and timer APIs, and its availability is controlled by public feature-test macros plus uClibc realtime configuration.

## Risks

The function returns the underlying syscall result directly and does not resume sleeping after signal interruption, so callers receive `-1` with `errno == EINTR` and must handle remaining time themselves. The fallback `select()` implementation may have different precision, signal, and timeout mutation behavior from `nanosleep()`. Large `usec` values are converted through `long int`, which can overflow on narrow platforms if `__useconds_t` is wider than `long`.

## Test and Build Signals

Build signals include successful compilation in both realtime and non-realtime configurations and exclusion when neither BSD nor POSIX.1-1998 feature macros expose the API. Runtime tests should verify zero-duration behavior, short sleeps, sleeps longer than one second, and signal interruption. Configuration testing should compare the `nanosleep()` and `select()` branches for return values and `errno` behavior.
