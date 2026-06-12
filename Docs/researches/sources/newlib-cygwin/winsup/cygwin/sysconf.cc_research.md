# Research: sources/newlib-cygwin/winsup/cygwin/sysconf.cc

## Purpose

This file implements runtime configuration-query APIs for Cygwin: `sysconf`, `confstr`, Linux-compatible processor/page helpers, and `sysinfo`. It maps POSIX `_SC_*` and `_CS_*` names to either constants or Windows/CPU-derived values.

It also exposes CPU cache query helpers used by `/proc/cpuinfo` formatting code.

## Important APIs and Data Structures

- `sysconf(int in)` dispatches `_SC_*` names through the `sca` table.
- `confstr(int in, char *buf, size_t len)` dispatches `_CS_*` strings through the `csa` table.
- `get_nprocs_conf`, `get_nprocs`, `get_phys_pages`, and `get_avphys_pages` are exported Linux-style helpers.
- `sysinfo(struct sysinfo *info)` fills Linux-like uptime, RAM, swap, process count, and load fields.
- `get_cpu_cache_intel(int in, uint32_t maxf)` and `get_cpu_cache_amd(int in, uint32_t maxe)` compute cache size, associativity, and line size.
- `cpuid2_cache_desc` and `cpuid2_cache_descriptor[]` describe legacy Intel CPUID leaf 2 cache descriptors.
- `sca[]` stores either constants or function pointers for `_SC_*` names; `csa[]` stores length/string pairs for `_CS_*` names.

## Control Flow

`sysconf` bounds-checks the input against `SC_MIN` and `SC_MAX`, then either returns a constant from `sca[]` or calls the associated function pointer. Invalid or unsupported names set `EINVAL` and return `-1`.

Processor counts use `GetLogicalProcessorInformationEx(RelationGroup)` and sum either maximum or active processors. Physical and available page counts use `NtQuerySystemInformation` and normalize from native page counters to Cygwin's allocation-granularity/page-size units.

CPU cache queries first identify the CPU vendor using CPUID leaf 0. Intel uses deterministic cache parameters from CPUID leaf 4 when available and falls back to descriptor bytes from leaf 2. AMD and Hygon use extended leaves `0x80000005` and `0x80000006`, with an associativity lookup table.

`confstr` validates the `_CS_*` index, copies a bounded string if a buffer and nonzero length are supplied, and returns the full stored length. `sysinfo` separately queries uptime, memory, pagefile/swap, and Cygwin process count, then fills unsupported Linux fields with zero.

## Dependencies

- Windows/NT APIs: `NtQuerySystemInformation`, `GetLogicalProcessorInformationEx`, `GlobalMemoryStatusEx`.
- CPU feature helper: `cpuid`.
- Cygwin runtime globals and utilities: `wincap`, `winpids`, `tmp_pathbuf`, `debug_printf`, `__seterrno_from_nt_status`.
- POSIX/newlib constants from `<unistd.h>`, `<sys/param.h>`, and `<sys/sysinfo.h>`.
- NT information structures from `ntdll.h`.

## Integration Points

`sysconf` and `confstr` are libc ABI functions used by portable programs to discover runtime limits and options. The cache helper functions are also called from CPU information formatting outside this file, so their behavior affects both `sysconf(_SC_LEVEL*_*)` and proc-style CPU reporting.

`sysinfo` integrates Linux-compatible system summary reporting with Cygwin's process table via `winpids`, Windows memory APIs, and native system timing/pagefile queries.

## Risks

- The `sca[]` table assumes `_SC_*` enum values are dense and aligned with the comments. Header changes require synchronized table updates.
- CPU cache reporting is vendor-specific and can return zero for unsupported vendors, newer cache levels, virtualized CPUs, or CPUID leaves not covered by the legacy logic.
- `get_nproc_values` iterates processor groups but indexes `GroupInfo[0]` inside a loop over `MaximumGroupCount`; if processor group layout assumptions change, counts may be inaccurate.
- `sysinfo` has fallback swap calculations that subtract total physical memory from available pagefile values, which may be approximate on modern Windows systems.
- Several unsupported POSIX options intentionally return `-1` as a value, while invalid names set `EINVAL`; callers distinguish these by checking errno.

## Test and Build Signals

Tests should validate `sysconf` for constants, invalid names, page size, processor counts, memory pages, and cache queries on Intel, AMD/Hygon, and unknown/virtual CPUs. `confstr` needs buffer-length, null-buffer, and invalid-name coverage. `sysinfo` should be checked for null pointer `EFAULT`, nonzero memory units, plausible RAM/swap values, and process count population.

Build signals include successful compilation against the `_SC_*` and `_CS_*` enum ranges and availability of NT information structures and CPUID helper declarations.
