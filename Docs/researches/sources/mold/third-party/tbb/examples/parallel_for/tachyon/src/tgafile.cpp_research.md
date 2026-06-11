# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/tgafile.cpp

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/tgafile.cpp`
- Purpose: Implements minimal 24-bit uncompressed TGA writing and reading.
- Key symbols: `createtgafile`, `opentgafile`, `writetgaregion`, `readtga`.
- Dependencies/integration: Uses `rt_ui_message`, `rt_getmem`, and `imageio.hpp` error codes; region writes are designed for renderer output tiles/scanlines.
- Risks/study notes: File I/O is very manual and assumes a narrow TGA subset (`format == 2`, `depth == 24`); coordinate math in `writetgaregion()` is 1-based/18-byte-header sensitive; `readtga()` trusts allocations and mostly ignores malformed-header edge cases.
