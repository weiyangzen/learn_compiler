# Research: sources/uclibc-ng/libc/unistd/sysconf.c

## Purpose

`sysconf.c` implements uClibc-ng's `sysconf(int name)` runtime query API and a few supporting helpers for memory and processor counts. It maps `_SC_*` names to compile-time limits, POSIX/XOPEN feature macros, runtime resource limits, or Linux proc/sysfs probes. The file also exposes `get_phys_pages()` and `get_avphys_pages()` helpers for page-count queries.

## Important APIs and Data Structures

- `long int sysconf(int name)` is the central public API and is hidden internally with `libc_hidden_def(sysconf)`.
- `long int get_phys_pages(void)` and `long int get_avphys_pages(void)` call `sysinfo()` and scale `totalram` or `freeram` by `mem_unit` and `getpagesize()`.
- `static int nprocessors_onln(void)` counts online processors from `/proc/stat` CPU rows, with a `/proc/cpuinfo` fallback and a SPARC-specific `ncpus active` parser.
- `static int nprocessors_conf(void)` counts configured CPUs from `/sys/devices/system/cpu/cpu*`, with SPARC `/proc/stat` and generic online-count fallbacks.
- `RETURN_NEG_1` and `RETURN_FUNCTION(f)` abstract normal runtime behavior versus `_UCLIBC_GENERATE_SYSCONF_ARCH` code-generation mode, where special `errno` values mark defaults or dynamic values.
- Constants such as `legacy_ARG_MAX`, `TTYNAME_BUFLEN`, `__UCLIBC_CLK_TCK_CONST`, `__UCLIBC_GRP_BUFFER_SIZE__`, `and __UCLIBC_PWD_BUFFER_SIZE__` provide uClibc-specific returned limits.

## Control Flow

`sysconf()` switches on `name`. Unknown names set `errno` to `EINVAL` and return `-1`. For `_SC_ARG_MAX`, it first asks `getrlimit(RLIMIT_STACK)` and returns the greater of the legacy value and one quarter of the current stack limit, falling back to `ARG_MAX` or `legacy_ARG_MAX` if the resource query fails.

Most feature queries return `1`, a POSIX/XOPEN version constant, or `RETURN_NEG_1` depending on whether the corresponding compile-time macro is available. Limit queries return macros from headers when defined, uClibc configuration constants for password/group reentrant buffer sizes, and fixed values for cases such as login and TTY name lengths.

Runtime queries call helper functions through `RETURN_FUNCTION: _SC_OPEN_MAX uses getdtablesize()`, `_SC_NPROCESSORS_CONF and _SC_NPROCESSORS_ONLN use processor probes`, `and _SC_PHYS_PAGES and _SC_AVPHYS_PAGES use sysinfo(). _SC_MONOTONIC_CLOCK is guarded by __UCLIBC_HAS_REALTIME__ and __NR_clock_getres; it calls clock_getres(CLOCK_MONOTONIC`, `NULL)` before reporting support.

Processor helpers prefer modern Linux filesystems but keep compatibility fallbacks. `nprocessors_onln()` parses `/proc/stat` rows named `cpu` followed by a digit, then tries `/proc/cpuinfo`; `nprocessors_conf()` scans `/sys/devices/system/cpu` for `cpuN` directories and otherwise falls back to architecture-specific or online counts. Both return at least `1`.

## Dependencies

The implementation depends on libc headers for limits, errno, resource limits, directory iteration, sysinfo, time, and unistd declarations. It depends on uClibc internals from `features.h`, `sysdep.h for native-thread configurations`, `and internal/parse_config.h for parsing /proc/stat`, `/proc/cpuinfo`, `and SPARC-specific fields. Runtime dependencies include Linux /proc`, `/sys/devices/system/cpu`, `getrlimit()`, `getpagesize()`, `getdtablesize()`, `sysinfo()`, `and optionally clock_getres()`.

## Integration Points

This file backs libc callers of `sysconf()` and therefore influences portable applications querying POSIX limits, thread support, realtime support, CPU counts, physical memory, and XOPEN capabilities. Its constants must stay aligned with related uClibc code, especially password/group reentrant buffer sizes and the comment noting TTY name length consistency. The `_UCLIBC_GENERATE_SYSCONF_ARCH` mode is an integration point for architecture table generation, where dynamic values are signaled rather than directly computed.

## Risks

The processor-count code is Linux-filesystem dependent and can undercount unusual CPU directory layouts because it only accepts entries whose `d_type` is `DT_DIR` and names beginning with `cpu` plus a digit. `get_phys_pages()` and `get_avphys_pages()` ignore the return value of `sysinfo()`, so failure would leave the local structure unreliable. The memory scaling assumes `ps` and `mem_unit` divide cleanly in one direction. Many returned values are compile-time feature claims rather than runtime probes, so misconfigured headers or uClibc options can report inaccurate capability. The global switch is easy to regress when adding `_SC_*` cases because `-1` can mean either unsupported-with-unchanged-errno by POSIX convention or invalid-with-`EINVAL`.

## Test and Build Signals

Build signals include successful compilation with and without regex, native threads, realtime support, and architecture generation mode, plus a defined `__UCLIBC_CLK_TCK_CONST. Runtime validation should query representative constants (_SC_CLK_TCK`, `_SC_OPEN_MAX`, `_SC_ARG_MAX)`, `feature gates (_SC_THREADS`, `_SC_XOPEN_CRYPT)`, `runtime probes (_SC_NPROCESSORS_CONF`, `_SC_NPROCESSORS_ONLN`, `_SC_PHYS_PAGES`, `_SC_AVPHYS_PAGES)`, `invalid names with EINVAL`, `and monotonic clock support on kernels with and without the syscall. Tests should cover environments lacking /proc/stat`, `/proc/cpuinfo`, `or /sys/devices/system/cpu` to verify fallback-to-one behavior.
