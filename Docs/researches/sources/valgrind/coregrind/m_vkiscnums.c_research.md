# Research: sources/valgrind/coregrind/m_vkiscnums.c

## Purpose

`m_vkiscnums.c` provides the implementation side of syscall-number formatting for Valgrind's kernel-interface syscall-number headers. It turns raw syscall numbers into short diagnostic strings and enforces selected hardcoded MIPS syscall-number assumptions at compile time.

## Important APIs and Data Structures

- `VG_(sysnum_string)(Word sysnum)` is implemented separately for Linux, FreeBSD, Darwin, and Solaris.
- Linux and FreeBSD format syscall numbers as decimal strings.
- Darwin decodes Valgrind's syscall class into `mach`, `unix`, `mdep`, `diag`, or `UNKNOWN`, followed by the class-local index.
- Solaris decodes classic and fasttrap syscall classes and appends the class-local index.
- `STATIC_ASSERT` checks verify hardcoded MIPS `__NR_pipe` and `__NR_pipe2` values used elsewhere.

## Control Flow

The function body is selected entirely by OS preprocessor branches. Each implementation writes into a static buffer and returns its address. Darwin and Solaris use class-extraction macros to choose a prefix before formatting the syscall index. Linux MIPS branches additionally compile-time-check syscall values to protect code that duplicated those numbers to avoid module cycles.

## Dependencies

The file depends on `pub_core_vkiscnums.h` for syscall-number macros, class/index extraction helpers, and platform syscall constants, plus core print formatting helpers from `pub_core_libcprint.h`.

## Integration Points

Formatted syscall numbers are used in diagnostics, tracing, debug logs, and syscall-wrapper reporting. The MIPS compile-time checks integrate with `include/pub_tool_basics.h`, which hardcodes pipe syscall numbers in `sr_EQ` logic.

## Risks

The returned string uses a static buffer, so callers must consume or copy it before another call overwrites it. Formatting intentionally returns numbers/classes rather than symbolic syscall names. If class extraction macros or hardcoded syscall numbers drift from kernel headers, diagnostics become misleading or MIPS builds fail through the intended assertions.

## Test and Build Signals

Build signals include successful OS-branch compilation and passing MIPS static assertions. Runtime signals include readable syscall diagnostics such as raw Linux numbers, Darwin class-qualified numbers, and Solaris fasttrap-qualified numbers without buffer truncation for expected `Word` ranges.
