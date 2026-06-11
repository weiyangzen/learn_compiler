# Research: sources/mold/third-party/tbb/examples/parallel_for/seismic/seismic_video.hpp

Source group: `group-007396-c7ed715b3c87`
Grouped report: `Docs/researches/groups/group-007396-c7ed715b3c87_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/seismic/seismic_video.hpp`
Purpose: declaration of the `SeismicVideo` GUI wrapper over the shared video base. Important symbols: `initIsParallel`, `Universe& u_`, `numberOfFrames_`, `threadsHigh`, overridden `on_mouse`, `on_process`, `on_key`, and optional Win32 window-class state. Dependencies/integration: mediates between UI events and the `Universe` simulation. Risks/study notes: `numberOfFrames_ == 0` means unbounded processing loop; negative values are documented as undefined.
