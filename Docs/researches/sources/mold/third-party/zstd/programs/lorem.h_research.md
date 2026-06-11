# Research: sources/mold/third-party/zstd/programs/lorem.h

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/programs/lorem.h`
Purpose: public interface for the lorem generator. Key API: `LOREM_genBuffer()` for full-buffer generation and `LOREM_genBlock()` for optional first-sentence and single-paragraph modes. Dependencies: only `<stddef.h>`. Integration: thin ABI surface used by other `programs/` or `tests/` code. Risks/study notes: comments define semantics well; callers must provide writable buffers and not expect NUL termination.
