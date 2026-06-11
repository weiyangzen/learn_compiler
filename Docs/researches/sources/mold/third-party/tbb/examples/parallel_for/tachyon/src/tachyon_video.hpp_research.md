# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/tachyon_video.hpp

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/tachyon_video.hpp`
- Purpose: Declares the Tachyon-specific `video` subclass used by the example UI.
- Key symbols: `tachyon_video` adds `updating_mode`, `recycling`, `pausing`, and overrides `on_process()` and `on_key(int)`; exports global `tachyon_video *video`.
- Dependencies/integration: Inherits from `common/gui/video.hpp` and is referenced by tracing backends for pixel output and frame progression.
- Risks/study notes: The global `video` pointer is central to rendering and UI coordination, so lifetime/order-of-initialization bugs would be high impact.
