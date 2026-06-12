# Research: sources/uclibc-ng/include/poll.h

## Purpose

`poll.h` is a compatibility forwarding header that exposes POSIX polling declarations by including `<sys/poll.h>`.

## Important APIs and Data Structures

It defines no local APIs or data structures. All visible items, such as `struct pollfd`, `nfds_t`, `poll`, `and event masks`, `come from sys/poll.h`.

## Control Flow

Control flow is a single preprocessor include. Any include guards, feature gates, and declarations are delegated to the target `sys/poll.h` implementation.

## Dependencies

The only dependency is `<sys/poll.h>`.

## Integration Points

It integrates with portable programs that include `<poll.h>` rather than `<sys/poll.h>` and expect POSIX names to appear.

## Risks

The risk is entirely in the forwarded header: if `sys/poll.h` is missing, misconfigured, or incompatible with feature macros, this wrapper provides no fallback.

## Test and Build Signals

Signals are compiling a small program including `<poll.h>` and using `struct pollfd` plus `poll` under the desired feature macro set.
