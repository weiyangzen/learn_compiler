# Research: sources/valgrind/coregrind/m_commandline.c

## Purpose
This file splits the launcher-provided argv into Valgrind options and client arguments, while augmenting Valgrind options from `~/.valgrindrc`, `$VALGRIND_OPTS`, and `./.valgrindrc` unless explicitly disabled.

## Important APIs and Data Structures
- The exported API is `VG_(split_up_argv)(Int argc, HChar **argv)`.
- `VG_(args_for_valgrind)` receives Valgrind options.
- `VG_(args_for_client)` receives client arguments, excluding the client executable name.
- `VG_(args_the_exename)` stores the client executable as typed on the command line.
- `VG_(args_for_valgrind_noexecpass)` records how many augmented options should not be forwarded to child Valgrind execs.
- Internal helpers are `add_string`, `read_dot_valgrindrc`, and `add_args_from_string`.

## Control Flow
- `VG_(split_up_argv)` is guarded by a static `already_called` assertion.
- It first scans launcher argv after the stage2 executable name, collecting Valgrind options until `--` or the first non-option.
- `--command-line-only=yes` disables rc/env augmentation; `--command-line-only=no` re-enables it.
- The next argument, if present, becomes the client executable; remaining arguments become client arguments.
- If augmentation is enabled, options are appended from home rc, environment, and current-directory rc, then command-line options are appended last.
- `add_args_from_string` destructively tokenizes whitespace-separated option strings with simple single- and double-quote handling.

## Dependencies
- Uses core wrappers for file I/O, stat, environment lookup, process uid, strings, allocation, messages, and XArray storage.
- Reads `VALGRIND_OPTS` and startup working directory through core helper APIs.
- Stores results in globals declared by `pub_core_clientstate.h`.

## Integration Points
- `m_main` calls this during startup before option parsing.
- Child exec handling uses `VG_(args_for_valgrind_noexecpass)` to avoid propagating rc/env-derived options.
- Security-sensitive rc-file loading depends on ownership, regular-file, and world-writable checks before reading.

## Risks
- Tokenization is intentionally simple and does not implement full shell parsing.
- `read_dot_valgrindrc` allocates strings that are intentionally not freed because tokens point into those buffers.
- Security checks must remain strict; relaxing ownership or mode checks would reintroduce rc-file injection risk.
- Current-directory rc is skipped when it matches `$HOME`; missing cwd also disables it.

## Test and Build Signals
- Unit or integration tests should cover `--`, no client executable, rc/env option ordering, `--command-line-only`, quoted rc/env strings, and client argument preservation.
- Security tests should verify that world-writable, non-regular, or wrong-owner `.valgrindrc` files are ignored with a user message.
- Startup regressions will show up as incorrect `VG_(args_for_valgrind)` and `VG_(args_for_client)` contents.
