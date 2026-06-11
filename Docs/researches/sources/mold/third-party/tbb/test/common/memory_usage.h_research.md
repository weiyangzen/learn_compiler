# Research: sources/mold/third-party/tbb/test/common/memory_usage.h

Source group: `group-007413-d148b27f8784`
Grouped report: `Docs/researches/groups/group-007413-d148b27f8784_research.md`

## `sources/mold/third-party/tbb/test/common/memory_usage.h`
Cross-platform memory-usage and THP inspection helpers for tests. `utils::GetMemoryUsage` reads Windows process counters, Linux `/proc/self/status`, or macOS Mach task info; `UseStackSpace` recursively consumes stack; Unix-only helpers inspect transparent huge page state via `parseFile` utilities from tbbmalloc sources. Integration is diagnostic rather than algorithmic; risks are OS-specific parsing assumptions, partial platform support, and reliance on procfs/sysfs file formats.
