# Research: sources/uclibc-ng/include/lastlog.h

## Purpose
Provides BSD-compatible inclusion of the `struct lastlog` definition. The header itself is a compatibility shim and delegates the actual type definition to `<utmp.h>`.

## Important APIs/Data Structures
No direct APIs or structs are declared here. Its exported effect is making `struct lastlog` visible through the inclusion chain where `bits/utmp.h` is pulled by `<utmp.h>`.

## Control Flow
There is no runtime or conditional flow. Inclusion simply forwards to `<utmp.h>`.

## Dependencies
Depends only on `<utmp.h>`, and transitively on uClibc's utmp bit definitions.

## Integration Points
Used by applications and legacy code that include `<lastlog.h>` rather than `<utmp.h>` to inspect login accounting records.

## Risks
Because this file lacks its own include guard, repeated inclusion relies on `<utmp.h>` guards. Any divergence between BSD expectations and uClibc's `struct lastlog` layout belongs to the utmp layer, not this shim.

## Test/Build Signals
A compile-only test including `<lastlog.h>` and declaring `struct lastlog ll;` is the meaningful signal.
