# Research: sources/newlib-cygwin/newlib/libc/sys/rtems/include/sys/poll.h

## Purpose
Defines pollfd, event flags, nfds_t, and poll/ppoll function declarations. It is declaration-only in this source set, so behavior is compile-time ABI/API exposure rather than runtime execution. The file is 117 lines / 4135 bytes.

## Important APIs/Data Structures
Visible macro surface:
- `_SYS_POLL_H_`
- `POLLIN` = `0x0001		/* any readable data available */`
- `POLLPRI` = `0x0002		/* OOB/Urgent readable data */`
- `POLLOUT` = `0x0004		/* file descriptor is writeable */`
- `POLLRDNORM` = `0x0040		/* non-OOB/URG data available */`
- `POLLWRNORM` = `POLLOUT		/* no write type differentiation */`
- `POLLRDBAND` = `0x0080		/* OOB/Urgent readable data */`
- `POLLWRBAND` = `0x0100		/* OOB/Urgent data can be written */`
- `POLLINIGNEOF` = `0x2000		/* like POLLIN, except ignore EOF */`
- `POLLRDHUP` = `0x4000		/* half shut down */`
- `POLLERR` = `0x0008		/* some poll error occurred */`
- `POLLHUP` = `0x0010		/* file descriptor was "hung up" */`
- `POLLNVAL` = `0x0020		/* requested events "invalid" */`
- `POLLSTANDARD` = `(POLLIN|POLLPRI|POLLOUT|POLLRDNORM|POLLRDBAND|\`
- ... plus 1 additional macro definitions.

Visible typedefs:
- `unsigned int nfds_t`

Visible structures:
- `pollfd`
- `timespec`

Visible function declarations:
- `poll`
- `ppoll`

## Control Flow
There is no runtime control flow. The effective flow is preprocessor-driven: include guards prevent duplicate definitions, visibility and feature macros select declarations, and consumers receive constants, typedefs, structures, and prototypes at compile time.

## Dependencies
Visible includes are `<sys/cdefs.h>`, `<signal.h>`. These are compile-time dependencies; only files in this work item were inspected for this report.

## Integration Points
Descriptor multiplexing code uses this header for poll event flags, pollfd layout, and poll entry points. Referenced external headers or implementations are integration boundaries unless they are also in the listed file set.

## Risks
- Macro values are ABI-visible; changing flags, command numbers, sizes, or limits can break source compatibility or binary expectations.
- Structure layout and padding are part of the library/application or user/kernel contract.
- Function declarations must match the linked implementation to avoid calling-convention or link failures.

## Test/Build Signals
Compile-only smoke tests should include this header in C and C++ translation units, preferably beside adjacent listed headers that share the same types. ABI-sensitive headers should also have selected `sizeof`, field-availability, and representative macro-value assertions. No standalone executable test is present in this file.
