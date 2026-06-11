# Research: sources/mold/third-party/tbb/examples/parallel_reduce/pi/common.h

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/parallel_reduce/pi/common.h`
- Purpose: Shared types, globals, kernels, and threading wrapper for the pi example.
- Key symbols: `number_t`, `pi_t`, globals `chunk_size`, `num_intervals`, `step`, `silent`, `pi_kernel`, `pi_slice_kernel`, `threading`, `compute_pi_parallel`.
- Dependencies/integration: Included by both `main.cpp` and `pi.cpp`; `threading` abstracts `global_control` lifetime.
- Risks/study notes: `pi_slice_kernel` assumes the passed range length is valid; the chunk abstraction is designed to align with vector-register-friendly multiples.
