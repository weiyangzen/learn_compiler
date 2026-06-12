# Research: sources/uclibc-ng/include/net/ppp-comp.h

## Purpose
Provides a compatibility wrapper for PPP compression definitions.

## Important APIs/Data Structures
No local declarations are present. The header exports the PPP compression structures, constants, and option definitions from `<linux/ppp-comp.h>`.

## Control Flow
There is no include guard or conditional logic in this file; it directly includes the Linux kernel header.

## Dependencies
Depends entirely on `<linux/ppp-comp.h>`.

## Integration Points
Used by PPP compression configuration code and by PPP daemon builds expecting the traditional `<net/ppp-comp.h>` path.

## Risks
Absence of a local include guard relies on the kernel header's own protection. ABI/API content varies with kernel headers.

## Test/Build Signals
Compile tests should include this header after normal system headers and verify expected PPP compression symbols from the kernel header are available.
