# Research: sources/mold/third-party/tbb/examples/parallel_for/seismic/seismic_video.cpp

Source group: `group-007396-c7ed715b3c87`
Grouped report: `Docs/researches/groups/group-007396-c7ed715b3c87_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/seismic/seismic_video.cpp`
Purpose: GUI event handling and frame-processing loop for the seismic simulation. Important symbols: `SeismicVideo::titles`, mouse handler to inject pulses, key handler toggling serial/parallel/update state, `on_process()` running update frames under a `global_control`, and Win32 `WndProc`/About dialog plumbing behind feature guards. Dependencies/integration: drives `Universe::SerialUpdateUniverse` or `ParallelUpdateUniverse`; coupled to resource IDs on Windows. Risks/study notes: GUI thread sets a fixed max parallelism for the whole processing loop; update mode toggling is simple state mutation with no synchronization concerns because it stays in the UI thread model.
