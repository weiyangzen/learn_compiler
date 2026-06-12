# Research: sources/newlib-cygwin/newlib/libc/sys/rtems/include/sys/filio.h

## Purpose
Defines file-descriptor ioctl command constants using the common ioctl command encoder. It is declaration-only in this source set, so behavior is compile-time ABI/API exposure rather than runtime execution. The file is 90 lines / 3763 bytes.

## Important APIs/Data Structures
Visible macro surface:
- `_SYS_FILIO_H_`
- `FIOCLEX` = `_IO('f', 1)		/* set close on exec on fd */`
- `FIONCLEX` = `_IO('f', 2)		/* remove close on exec */`
- `FIONREAD` = `_IOR('f', 127, int)	/* get # bytes to read */`
- `FIONBIO` = `_IOW('f', 126, int)	/* set/clear non-blocking i/o */`
- `FIOASYNC` = `_IOW('f', 125, int)	/* set/clear async i/o */`
- `FIOSETOWN` = `_IOW('f', 124, int)	/* set owner */`
- `FIOGETOWN` = `_IOR('f', 123, int)	/* get owner */`
- `FIODTYPE` = `_IOR('f', 122, int)	/* get d_flags type part */`
- `FIOGETLBA` = `_IOR('f', 121, int)	/* get start blk # */`
- `FIODGNAME` = `_IOW('f', 120, struct fiodgname_arg) /* get dev. name */`
- `FIONWRITE` = `_IOR('f', 119, int)	/* get # bytes (yet) to write */`
- `FIONSPACE` = `_IOR('f', 118, int)	/* get space in send queue */`
- `FIOSEEKDATA` = `_IOWR('f', 97, off_t)	/* SEEK_DATA */`
- ... plus 5 additional macro definitions.

Visible structures:
- `fiodgname_arg`
- `fiobmap2_arg`
- `shm_largepage_conf`
- `fiodgname_arg32`

Visible function declarations:
- `fiodgname_buf_get_ptr`

## Control Flow
There is no runtime control flow. The effective flow is preprocessor-driven: include guards prevent duplicate definitions, visibility and feature macros select declarations, and consumers receive constants, typedefs, structures, and prototypes at compile time.

## Dependencies
Visible includes are `<sys/_types.h>`, `<sys/ioccom.h>`. These are compile-time dependencies; only files in this work item were inspected for this report.

## Integration Points
Application and library code include this header to obtain RTEMS/Newlib compatibility definitions that must remain aligned with the target runtime. Referenced external headers or implementations are integration boundaries unless they are also in the listed file set.

## Risks
- Macro values are ABI-visible; changing flags, command numbers, sizes, or limits can break source compatibility or binary expectations.
- Structure layout and padding are part of the library/application or user/kernel contract.
- Function declarations must match the linked implementation to avoid calling-convention or link failures.

## Test/Build Signals
Compile-only smoke tests should include this header in C and C++ translation units, preferably beside adjacent listed headers that share the same types. ABI-sensitive headers should also have selected `sizeof`, field-availability, and representative macro-value assertions. No standalone executable test is present in this file.
