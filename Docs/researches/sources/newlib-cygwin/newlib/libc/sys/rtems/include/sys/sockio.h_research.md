# Research: sources/newlib-cygwin/newlib/libc/sys/rtems/include/sys/sockio.h

## Purpose
Defines socket and network-interface ioctl command numbers using sys/ioccom.h encodings. It is declaration-only in this source set, so behavior is compile-time ABI/API exposure rather than runtime execution. The file is 154 lines / 8303 bytes.

## Important APIs/Data Structures
Visible macro surface:
- `_SYS_SOCKIO_H_`
- `SIOCSHIWAT` = `_IOW('s',  0, int)		/* set high watermark */`
- `SIOCGHIWAT` = `_IOR('s',  1, int)		/* get high watermark */`
- `SIOCSLOWAT` = `_IOW('s',  2, int)		/* set low watermark */`
- `SIOCGLOWAT` = `_IOR('s',  3, int)		/* get low watermark */`
- `SIOCATMARK` = `_IOR('s',  7, int)		/* at oob mark? */`
- `SIOCSPGRP` = `_IOW('s',  8, int)		/* set process group */`
- `SIOCGPGRP` = `_IOR('s',  9, int)		/* get process group */`
- `SIOCGETVIFCNT` = `_IOWR('r', 15, struct sioc_vif_req)/* get vif pkt cnt */`
- `SIOCGETSGCNT` = `_IOWR('r', 16, struct sioc_sg_req) /* get s,g pkt cnt */`
- `SIOCSIFADDR` = `_IOW('i', 12, struct ifreq)	/* set ifnet address */`
- `SIOCGIFADDR` = `_IOWR('i', 33, struct ifreq)	/* get ifnet address */`
- `SIOCSIFDSTADDR` = `_IOW('i', 14, struct ifreq)	/* set p-p address */`
- `SIOCGIFDSTADDR` = `_IOWR('i', 34, struct ifreq)	/* get p-p address */`
- ... plus 66 additional macro definitions.

Visible structures:
- `ortentry`
- `sioc_vif_req`
- `sioc_sg_req`
- `ifreq`
- `ifconf`
- `oifaliasreq`
- `if_laddrreq`
- `ifaliasreq`
- `ifmediareq`
- `ifstat`
- ... plus 6 more visible entries in the file.

## Control Flow
There is no runtime control flow. The effective flow is preprocessor-driven: include guards prevent duplicate definitions, visibility and feature macros select declarations, and consumers receive constants, typedefs, structures, and prototypes at compile time.

## Dependencies
Visible includes are `<sys/ioccom.h>`. These are compile-time dependencies; only files in this work item were inspected for this report.

## Integration Points
Networking code uses this header as an ABI contract for address layouts, protocol constants, socket options, or ioctl numbers. Referenced external headers or implementations are integration boundaries unless they are also in the listed file set.

## Risks
- Macro values are ABI-visible; changing flags, command numbers, sizes, or limits can break source compatibility or binary expectations.
- Structure layout and padding are part of the library/application or user/kernel contract.

## Test/Build Signals
Compile-only smoke tests should include this header in C and C++ translation units, preferably beside adjacent listed headers that share the same types. ABI-sensitive headers should also have selected `sizeof`, field-availability, and representative macro-value assertions. No standalone executable test is present in this file.
