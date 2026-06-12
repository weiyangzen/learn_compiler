# Research: sources/valgrind/coregrind/launcher-freebsd.c

## Purpose

This file is the FreeBSD Valgrind stage-1 launcher. It is a normal host program, not Valgrind core runtime code, whose job is to inspect the requested client executable, select the matching Valgrind platform string, prepare launcher-related environment state, and `execve` the real stage-2 tool binary such as `memcheck-amd64-freebsd`.

## Important APIs/Data Structures

- `barf(format, ...)` reports fatal launcher errors to stderr and exits.
- `find_client(clientname)` searches `PATH` for an executable client when the command name has no slash. It returns either a static `PATH_MAX` buffer or the original client name.
- `select_platform(clientname)` reads the first 4096 bytes of a client file or script interpreter and returns a platform string such as `x86-freebsd`, `amd64-freebsd`, or `arm64-freebsd`.
- `main(argc, argv, envp)` parses launcher arguments, starts debug logging, selects the platform/tool, sets `VALGRIND_LAUNCHER`, and invokes the selected stage-2 binary.
- `valgrind_lib` defaults to `VG_LIBDIR` but can be overridden by the `VALGRIND_LIB` environment variable.

The main data inspected is the ELF header, with `Elf32_Ehdr`/`Elf64_Ehdr`, `EI_CLASS`, `EI_DATA`, `EI_OSABI`, and `e_machine` deciding the platform. FreeBSD launcher path discovery uses `sysctl` with `CTL_KERN`, `KERN_PROC`, `KERN_PROC_PATHNAME`, and `getpid()`.

## Control Flow

Startup begins with a pre-scan over `argv`: `-d` increments debug verbosity, `--tool=` selects a non-default tool, and the first non-option or the argument after `--` is treated as the client. Debug logging is then initialized via `VG_(debugLog_startup)`.

If no tool is specified, the launcher defaults to `memcheck`. If a client was provided, `select_platform` attempts platform detection; otherwise the compile-time `VG_PLATFORM` is used. Platform detection first resolves bare command names through `PATH`, opens the file, and reads a header. For scripts beginning with `#!`, it extracts the interpreter path and recursively classifies the interpreter. For ELF files, it distinguishes 32-bit x86 FreeBSD and 64-bit amd64/arm64 FreeBSD by byte order, OS ABI, and machine type.

After platform selection, `main` asks the kernel for the current launcher pathname through `sysctl(kern.proc.pathname)`. Failure is non-fatal but leaves trace-children support degraded. The environment is copied with one additional `VALGRIND_LAUNCHER=<path>` entry. Finally, `toolfile` is built as `<valgrind_lib>/<toolname>-<platform>` and `execve` replaces the launcher. If `execve` fails, it reports the failed tool/platform pair and exits.

## Dependencies

The file uses normal C library and FreeBSD system interfaces: `open`, `read`, `close`, `access`, `getenv`, `malloc`, `sysctl`, `execve`, ELF headers, and string functions including `strlcpy`/`strlcat`. It also includes Valgrind public headers for debug logging, virtual kernel interface types, `VALGRIND_LIB`, `VALGRIND_LAUNCHER`, and generated platform macros.

## Integration Points

This launcher is the user-visible `valgrind` executable for FreeBSD builds. It bridges user command-line invocation to the per-tool/per-platform stage-2 executable under `VG_LIBDIR` or `VALGRIND_LIB`. The `VALGRIND_LAUNCHER` environment entry is consumed later by Valgrind when handling recursive executions, especially `--trace-children=yes`.

It shares the same conceptual contract as the Linux/Solaris launcher but uses FreeBSD-specific path discovery and a narrower platform classifier.

## Risks

- `find_client` uses a static `PATH_MAX` buffer and does not explicitly diagnose truncation from `strlcpy`/`strlcat`.
- Script interpreter parsing returns `NULL` if the shebang line lacks a terminating whitespace/newline within the read buffer; unusual scripts can fall back to `VG_PLATFORM`.
- Platform selection only recognizes the FreeBSD ELF ABI and the explicitly handled architectures. Unsupported or stripped-down formats silently default at the `main` level.
- If `sysctl(kern.proc.pathname)` fails, Valgrind continues, but child tracing cannot reliably re-invoke the original launcher.
- `toolfile` construction trusts `toolname`, `platform`, and `VALGRIND_LIB`; bad values fail only at `execve`.

## Test/Build Signals

Build coverage depends on FreeBSD launcher builds and the availability of platform macros such as `VG_PLATFORM`, `VG_LIBDIR`, `EM_AARCH64`, and `ELFOSABI_FREEBSD`. Runtime smoke signals are successful `valgrind --tool=memcheck <client>` launches for 32-bit x86, amd64, and arm64 FreeBSD targets, plus script clients whose interpreters must be classified recursively. Useful negative checks include missing stage-2 binaries, unreadable clients, and a failed `kern.proc.pathname` sysctl to verify the non-fatal warning path.
