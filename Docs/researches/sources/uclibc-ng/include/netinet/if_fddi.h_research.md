# Research: sources/uclibc-ng/include/netinet/if_fddi.h

## Purpose
Defines FDDI network header compatibility declarations backed by Linux FDDI constants.

## Important APIs/Data Structures
Includes `<linux/if_fddi.h>`. Under `__USE_BSD`, defines `struct fddi_header` with frame-control, destination host, and source host fields using `FDDI_K_ALEN`.

## Control Flow
Only the BSD header struct is feature-gated; kernel constants are always imported.

## Dependencies
Includes `<sys/cdefs.h>`, `<sys/types.h>`, `<asm/types.h>`, `and <linux/if_fddi.h>`.

## Integration Points
Used by legacy FDDI packet parsing and network tooling that expects BSD names.

## Risks
Depends on kernel/architecture headers for fixed-width types and constants. FDDI is legacy, so build coverage may be sparse.

## Test/Build Signals
Compile tests under BSD feature mode should instantiate `struct fddi_header` and verify address array sizes.
