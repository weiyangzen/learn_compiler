# Research: sources/make/src/output.c

## Purpose

`output.c` implements GNU Make's stdout/stderr handling, diagnostics, directory enter/leave tracing, output synchronization, and formatted message/error/fatal output. It ensures parallel jobs can collect output into temp files and dump it coherently under a lock, while normal make diagnostics share consistent prefixes and cleanup behavior.

## Important APIs/Data Structures

- Global `struct output *output_context` selects the active synchronized-output target, and `stdio_traced` records whether an enter-directory message has been emitted.
- `struct output` is defined in `output.h` with `out`, `err`, and `syncout` fields.
- Internal helpers include `_outputs()`, `log_working_directory()`, `pump_from_tmp()`, `output_tmpfd()`, `setup_tmpfile()`, and `get_buffer()`.
- Public output lifecycle APIs: `output_init()`, `output_close()`, `output_start()`, `outputs()`, and `output_dump()` when output sync is enabled.
- Diagnostic APIs implemented here for `makeint.h`: `message()`, `error()`, `fatal()`, `format()`, `perror_with_name()`, `pfatal_with_name()`, and `out_of_memory()`.
- Static `fmtbuf` provides a reusable formatting buffer; static `stdout_flags` and `stderr_flags` preserve original append flags.

## Control Flow

Normal output goes through `outputs()`, which ignores empty messages, calls `output_start()`, then delegates to `_outputs()`. If `output_context` is active and synchronized, `_outputs()` appends the message to the selected temp descriptor; otherwise it writes and flushes stdout or stderr directly.

`output_init(NULL)` configures process stdio by forcing regular stdout/stderr descriptors into append mode. `output_init(&child_or_make_sync)` initializes a `struct output` with no temp descriptors and a `syncout` value derived from global `output_sync`. `output_start()` lazily creates output-sync temp files through `setup_tmpfile()` and emits enter-directory tracing for unsynchronized or recursive-sync output modes.

When synchronized output is closed or dumped, `output_dump()` checks whether temp descriptors contain content, acquires the OS output-sync lock, optionally logs entering/leaving directory, copies temp content to real stdout/stderr via `pump_from_tmp()`, releases the lock, and truncates temp descriptors for reuse. `setup_tmpfile()` consults `check_io_state()` and creates one or two anonymous temp files, sharing stdout/stderr storage when the underlying descriptors are combined.

The diagnostic functions build formatted strings in `fmtbuf`, include program/makelevel or file/line prefixes, then emit through `outputs()`. `fatal()` appends the stop marker and exits through `die()`. `out_of_memory()` avoids heap allocation and writes a fixed error directly before exiting.

## Dependencies

`output.c` includes `makeint.h`, `output.h`, optional unistd/fcntl headers, Windows headers when needed, and `os.h`. It uses `writebuf()`, `get_tmpfd()`, `xrealloc()`, `program`, `makelevel`, `starting_directory`, `print_data_base_flag`, `output_sync`, `should_print_dir()`, `die()`, and OS hooks for descriptor state, inheritance, append flags, and output-sync locks.

## Integration Points

- `main.c` initializes global output, switches `OUTPUT_SET()`/`OUTPUT_UNSET()` around makefile-reading phases, and closes output during shutdown.
- `job.c` attaches `struct output` instances to child jobs so recipe output can be buffered by target/line/recurse mode.
- `posixos.c` supplies `check_io_state()`, `fd_set_append()`, `fd_reset_append()`, `fd_noinherit()`, `os_anontmp()`, and `osync_*()` used here.
- `misc.c` supplies temp-file and robust write helpers used for synchronized output and OOM reporting.
- Diagnostic macros in `makeint.h` route errors and fatal messages into these functions.

## Risks

- `fmtbuf` is static reusable storage; returned `format()` strings are overwritten by later diagnostics.
- `vsprintf()` relies on caller-supplied length estimates; wrong `len` arguments in callers can overflow despite sentinel assertions.
- Output-sync temp setup can recurse through diagnostics; `setup_tmpfile()` uses `in_setup` to avoid infinite recursion.
- Lock acquisition failure intentionally degrades to unsynchronized output; callers should not assume strict serialization after warnings.
- Directory trace messages depend on `stdio_traced`, `makelevel`, `starting_directory`, and output-sync mode; small changes can duplicate or omit enter/leave logs.
- Windows binary/text mode handling in `pump_from_tmp()` must preserve expected line-ending behavior.

## Test/Build Signals

- Diagnostic tests should verify message/error/fatal prefixes with and without file locations and recursive makelevels.
- `--print-directory`, `--no-print-directory`, `-C`, submake, and `-s` tests validate `log_working_directory()` and `should_print_dir()` integration.
- Parallel `--output-sync=line|target|recurse` tests validate temp buffering, lock acquisition, stdout/stderr separation or combination, and truncation for reuse.
- Tests redirecting stdout/stderr to the same and different files exercise `IO_COMBINED_OUTERR`.
- OOM and fatal-path behavior is hard to unit test but should be reviewed for no-allocation/cleanup assumptions.
