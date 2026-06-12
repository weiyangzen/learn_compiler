# Research: sources/newlib-cygwin/winsup/utils/ssp.c

## Purpose

`ssp.c` implements the Cygwin Single Step Profiler. It runs a target program under the Win32 debug API, single-steps instructions, records instruction hits over a caller-specified address range, tracks call edges, and writes a `gmon.out` file for `gprof`.

## Important APIs and Data Structures

- `gmonhdr` and `rawarc` define the emitted profiling format.
- `DllInfo` records loaded DLL base addresses and per-thread hit counts.
- `PendingBreakpoints` records temporary `int3` breakpoint patches.
- Global thread arrays track active thread IDs, handles, step flags, and return addresses.
- Important helpers include `add_breakpoint()`, `remove_breakpoint()`, `lookup_thread_id()`, `set_step_threads()`, `store_call_edge()`, `write_call_edges()`, `run_program()`, and `wide_strdup()`.

## Control Flow

`main()` parses tracing/profiling flags, reads `low_pc` and `high_pc`, allocates hit counters, and calls `run_program()`. `run_program()` creates the target suspended under `DEBUG_ONLY_THIS_PROCESS`, resumes it, then loops over debug events. Single-step and breakpoint exceptions update opcode counts, optional trace files, DLL counts, call edges, and hit buckets. Process exit stops the loop. `main()` then writes the gmon header, hit buffer, and call edges.

## Dependencies

The implementation depends on x86_64 Windows debug APIs, context registers, `ReadProcessMemory`/`WriteProcessMemory`, breakpoint patching, Cygwin version metadata, and `gprof`-compatible output assumptions.

## Integration Points

`ssp` integrates with target programs through `OutputDebugString("ssp on")` and `OutputDebugString("ssp off")` to selectively enable profiling. It also shares documentation content with `ssp.txt`.

## Risks

This profiler is extremely intrusive and slow, modifies target code bytes for breakpoints, and is implemented only for x86_64. Fixed-size arrays limit tracked threads, DLLs, and breakpoints. Tracing can produce very large files. Unexpected exceptions stop the run as not handled.

## Test and Build Signals

Build signals include x86_64-only compilation and Win32 debugging symbols. Runtime signals include valid `gmon.out`, correct selective enable/disable behavior, sane DLL usage output with `-l`, and useful failures for bad address ranges or process creation errors.
