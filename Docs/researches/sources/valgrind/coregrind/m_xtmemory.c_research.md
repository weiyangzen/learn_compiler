# Research: sources/valgrind/coregrind/m_xtmemory.c

## Purpose

`m_xtmemory.c` supports Valgrind's xtree memory reports. It aggregates current allocation counts or full allocation/free histories by execution context, then emits reports in callgrind or Massif-compatible formats based on the selected filename and `--xtree-memory` mode.

## Important APIs and Data Structures

- `XT_Allocs` values track currently allocated bytes and blocks. This file supplies init/add/sub/image/report callbacks for that value type.
- `XT_Full` tracks current allocated bytes/blocks, total allocated bytes/blocks, and total freed bytes/blocks.
- `full_xt` is the persistent `XTree` used when full xtree memory profiling is enabled.
- Public APIs include `VG_(XTMemory_Full_init)()`, `VG_(XTMemory_Full_alloc)()`, `VG_(XTMemory_Full_free)()`, `VG_(XTMemory_Full_resize_in_place)()`, and `VG_(XTMemory_report)()`.
- `produce_report()` selects Massif output for filenames containing `.ms` and callgrind output otherwise.
- `event_report_value_id` selects the numeric event emitted during Massif multi-snapshot output.

## Control Flow

Full profiling starts by creating `full_xt` with `XT_Full` aggregation callbacks. Allocation events add current and total allocation counters to the allocation execution context. Free events subtract current allocation from the original allocation context and add freed counters to the free execution context. In-place resize events add or subtract byte deltas without changing block counts.

`VG_(XTMemory_report)()` expands the requested output filename. For `None` and `Allocs` modes, it builds a temporary `XTree` by repeatedly calling the supplied `next_block()` iterator until it reports zero blocks, then prints current allocation events. For `Full` mode, it prints the persistent `full_xt`. `produce_report()` writes either callgrind-style event lines through `VG_(XT_callgrind_print)()` or one Massif snapshot per event through `VG_(XT_massif_print)()`.

## Dependencies

The file depends on `pub_core_xtree.h` for aggregation/reporting, `pub_core_xtmemory.h` for the public interface and `XT_Allocs`, options for `VG_(clo_xtree_memory)` and report filenames, file-name expansion, millisecond timers, Massif/callgrind print helpers, and execution-context pointers supplied by allocation tracking code.

## Integration Points

Memory tools and core allocation trackers call the full-mode event functions as allocations change. Monitor commands or finalization paths call `VG_(XTMemory_report)()` with a block iterator for current allocations. Report output integrates with callgrind consumers by default and Massif consumers when the filename contains `.ms`.

## Risks

`full_xt` must be initialized before full-mode event updates. Counter subtraction assumes free/resize events are paired with the original allocation execution context and size. Massif event selection is global through `event_report_value_id`, so reporting is not reentrant. Filename extension detection is a substring check for `.ms`, not a strict suffix. In `Vg_XTMemory_None`, explicit non-final reports still produce allocation reports, which is intentional but easy to misread.

## Test and Build Signals

Signals include successful callgrind and Massif report generation, correct current allocation totals after alloc/free/resize sequences, total allocation and free counters in full mode, no report at finalization when xtree memory is disabled, explicit monitor-style reports even when disabled, filename expansion using `--xtree-memory-file`, and readable event labels for all emitted metrics.
