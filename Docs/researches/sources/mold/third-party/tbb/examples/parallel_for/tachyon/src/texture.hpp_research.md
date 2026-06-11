# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/texture.hpp

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/texture.hpp`
- Purpose: Public declarations for Tachyon texture functions.
- Key symbols: Prototypes for all texture callbacks, `Noise`, and `InitTextures`.
- Dependencies/integration: Exposes the callback ABI used by `texture.texfunc` in `types.hpp`.
- Risks/study notes: `InitTextures` is declared twice; otherwise this is a thin C-style interface header.
