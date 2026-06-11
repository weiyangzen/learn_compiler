# Research: sources/mold/third-party/tbb/include/oneapi/tbb/blocked_range.h

Source group: `group-007399-430d426cc0e4`
Grouped report: `Docs/researches/groups/group-007399-430d426cc0e4_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/blocked_range.h`
- Purpose: core 1D Range-concept type used by `parallel_for`, `parallel_reduce`, `parallel_scan`, and other partitioned algorithms.
- Important symbols: template `blocked_range<Value>` with `begin()`, `end()`, `size()`, `grainsize()`, `empty()`, `is_divisible()`, split and proportional-split constructors; private `do_split` helpers.
- Dependencies: `_range_common.h` for `split`/`proportional_split` and range constraints, `version.h`.
- Integration role: foundational partitioning primitive reused directly and friended by higher-dimensional range types.
- Risks: requires `Value` to support subtraction/addition/order semantics expected by splitting logic; proportional split uses float math and documents inexactness for very large ranges.
- Study notes: declaration order of `my_end` before `my_begin` is intentionally required for the splitting constructor; assertions encode the key Range invariants.
