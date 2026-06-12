# Research: sources/valgrind/include/pub_tool_xtmemory.h

## Purpose

This header exposes helper APIs for producing xtree-based memory reports. It connects tool-level allocation/free observations to the generic XTree reporting machinery, supporting both allocation-summary mode and full allocation/free lifecycle profiling. It is a public interface for tools that want to generate `--xtree-memory` reports.

## Important APIs and Data Structures

- `XT_Allocs` holds an allocation summary with `SizeT nbytes` and `SizeT nblocks`.
- `VG_(XTMemory_Full_init)` initializes full xtree memory profiling with an instruction-pointer filter callback.
- `VG_(XTMemory_Full_alloc)`, `VG_(XTMemory_Full_free)`, and `VG_(XTMemory_Full_resize_in_place)` update full profiling state using allocation and free `ExeContext` values.
- `VG_(XTMemory_report)` emits a report to an explicit filename or to the command-line configured `--xtree-memory-file` target.

## Control Flow

For full memory profiling, a tool first calls `VG_(XTMemory_Full_init)`, then reports allocation, free, and in-place resize events as they happen. Each event supplies sizes and the relevant allocation/free execution contexts so the implementation can attribute live and released memory to call stacks. For allocation-summary or monitor-triggered reports, `VG_(XTMemory_report)` repeatedly calls the caller's `next_block` callback until it returns an `XT_Allocs` value with `nblocks == 0`. The report path depends on the `fini` flag and command-line options: final reports and runtime monitor reports can use different data sources.

## Dependencies

This header depends on types defined elsewhere in the Valgrind public tool API: `SizeT`, `HChar`, `Bool`, `ExeContext`, and `XT_filter_IPs_t`. It is tightly coupled to `pub_tool_xtree.h` for filtering semantics and report construction. It also depends on command-line options such as `--xtree-memory=none|allocs|full` and `--xtree-memory-file`.

## Integration Points

Memory-checking or heap-tracking tools integrate by calling the full-mode event APIs at allocation lifecycle boundaries. Tools that already maintain a heap table can integrate through `VG_(XTMemory_report)` by providing `next_block`, which streams currently allocated blocks and their allocation contexts. The filtering callback lets tools hide allocator frames or below-main frames consistently with generic XTree output.

## Risks

- Full-mode correctness depends on supplying the original allocation `ExeContext` to free and resize calls; using the free context as the allocation context would misattribute memory.
- `next_block` must terminate by setting `nblocks` to zero; otherwise report generation can loop indefinitely.
- The header exposes no ownership model for `ExeContext` pointers, so callers must ensure contexts remain valid according to Valgrind's execution-context subsystem.
- Report behavior changes with command-line options, so tests that assume one mode can silently exercise another if options are wrong.

## Test and Build Signals

Build checks should verify this header is included after the headers that define `ExeContext` and `XT_filter_IPs_t`. Runtime tests should cover full-mode alloc/free/resize attribution, allocs-mode reporting via `next_block`, monitor-style non-final reports with `fini == False`, final reports with `fini == True`, explicit versus default filenames, and filtering callbacks that drop selected stack frames or whole contexts.
