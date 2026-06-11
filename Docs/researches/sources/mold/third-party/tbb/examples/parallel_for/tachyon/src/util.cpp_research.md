# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/util.cpp

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/util.cpp`
- Purpose: Implements timing, sleeping, memory helpers, and fatal error/reporting utilities.
- Key symbols: `rt_sleep`, `gettimer`, `timertime`, `rt_meminuse`, `rt_getmem`, `rt_freemem`, `rtbomb`, `rtmesg`.
- Dependencies/integration: Cross-platform timing branches depend on macros from `machine.hpp`/`util.hpp`; memory accounting uses `rt_mem_in_use` from `global.hpp`; `rtbomb` funnels through UI and `rt_finalize`.
- Risks/study notes: `rt_freemem()` subtracts zero bytes, so memory accounting is inaccurate; Unix timer implementation is macro-driven and split across preprocessor branches; fatal paths call `std::exit(-1)` directly.
