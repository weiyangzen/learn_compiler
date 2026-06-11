# Research: sources/mold/third-party/tbb/examples/parallel_reduce/pi/pi.cpp

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/parallel_reduce/pi/pi.cpp`
- Purpose: Implements `parallel_reduce`-based pi computation and the `threading` wrapper around `global_control`.
- Key symbols: `reduce_body`, `compute_pi_parallel`, static `std::unique_ptr<tbb::global_control> gc`, `threading` ctor/dtor.
- Dependencies/integration: Consumes kernels and globals from `common.h`; range type is `tbb::blocked_range<number_t>`.
- Risks/study notes: `reduce_body::operator()` calls `pi_slice_kernel(r.begin(), r.size())`, which is incorrect because `pi_slice_kernel` interprets its first argument as an absolute starting index and second as slice length ending at `slice + slice_size`; ranges not aligned to zero likely compute wrong intervals.
