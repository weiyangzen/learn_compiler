# Research: sources/mold/third-party/zstd/contrib/pzstd/SkippableFrame.h

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/pzstd/SkippableFrame.h`
- Purpose: declaration and format documentation for the pzstd skippable-frame prelude.
- Important symbols/deps: constants `kSize=12`, magic `0x184D2A50`, `kFrameContentsSize=4`; methods `tryRead()`, `data()`, `frameSize()`.
- Risks/study notes: frame size is stored in 32 bits, so extremely large compressed chunks are unsupported by this scheme. The format is designed purely to recover frame boundaries for parallel decompression.
