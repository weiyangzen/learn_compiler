# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/ui.hpp

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/ui.hpp`
- Purpose: Declares UI message levels and callback-facing functions.
- Key symbols: `MSG_0`..`MSG_5`, `MSG_ERR`, `MSG_ABORT`, and the three UI functions.
- Dependencies/integration: Message severity constants are used across renderer, file I/O, and utility code.
- Risks/study notes: Pure C-style API; no declaration for the `set_rt_ui_*` helpers visible in `ui.cpp`, so those are likely internal or declared elsewhere.
