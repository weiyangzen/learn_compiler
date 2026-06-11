# Research: sources/mold/third-party/tbb/examples/graph/fgbzip2/CMakeLists.txt

Source group: `group-007395-e48c99c5ec81`
Grouped report: `Docs/researches/groups/group-007395-e48c99c5ec81_research.md`

## `sources/mold/third-party/tbb/examples/graph/fgbzip2/CMakeLists.txt`
- Purpose: build the `fgbzip2` example, which combines a bundled bzip2 implementation with TBB graph-based orchestration.
- Important configuration: executable includes compression/decompression/library sources plus the graph driver; links `TBB::tbb` and `Threads::Threads`; applies `${TBB_CXX_STD_FLAG}`.
- Platform details: MSVC + IntelLLVM adds CRT deprecation defines; MSVC + Intel/IntelLLVM forces `/FORCE:MULTIPLE /INCREMENTAL:NO`, likely to tolerate duplicate symbols or linker behavior in this imported codebase.
- Integration role: registers normal and perf run targets using `-b=9 -async` and the executable path as input.
- Risks/study notes: the example mixes a third-party codec codebase with local graph glue, so linker flags and symbol hygiene are part of the build story.
