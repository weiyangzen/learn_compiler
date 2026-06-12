# Research: sources/uclibc-ng/include/sys/sysinfo.h

## Purpose

`sources/uclibc-ng/include/sys/sysinfo.h` defines `struct sysinfo` and declares system memory/load helpers. In this subset it should be read as part of the system information API surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYS_SYSINFO_H 1`
- `#define _LINUX_SYSINFO_H`
- `#define SI_LOAD_SHIFT 16`
- `#define get_nprocs_conf() (sysconf(_SC_NPROCESSORS_CONF))`
- `#define get_nprocs() (sysconf(_SC_NPROCESSORS_ONLN))`

Important type declarations include:
- `struct sysinfo {`

Exported or inline callable declarations include:
- `extern int sysinfo (struct sysinfo *__info) __THROW;`
- `extern long int get_phys_pages (void) __THROW;`
- `extern long int get_avphys_pages (void) __THROW;`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYS_SYSINFO_H`, `_LINUX_SYSINFO_H`), preventing duplicate declarations in large include graphs. After preprocessing, consumers see declarations; runtime behavior lives in libc implementation objects, inline expansions, or kernel syscalls depending on the API.

## Dependencies

Direct dependencies are: `#include <features.h>`.

## Integration Points

Monitoring tools use it for uptime, load averages, memory, process counts, and processor counts.

## Risks

Struct layout and load scaling constants must match kernel ABI; processor helpers depend on `sysconf`.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/sysinfo.h>` under the target uClibc-ng configuration; compile declarations with warnings enabled to catch prototype, typedef, and attribute mismatches.
