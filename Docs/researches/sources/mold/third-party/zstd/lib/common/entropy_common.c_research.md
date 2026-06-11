# Research: sources/mold/third-party/zstd/lib/common/entropy_common.c

Source group: `group-007435-b47df6c6fde3`
Grouped report: `Docs/researches/groups/group-007435-b47df6c6fde3_research.md`

## `sources/mold/third-party/zstd/lib/common/entropy_common.c`
- Purpose/role: shared entropy helpers for FSE and HUF, including public error/version wrappers plus core table-stat deserializers `FSE_readNCount*()` and `HUF_readStats*()`. It integrates low-level bit helpers, `mem.h` loads, workspace-based FSE decompression, and optional BMI2-specialized bodies.
- Risks/study notes: header parsing is dense and correctness-sensitive; there are many corruption checks around table logs, symbol counts, and implied final weights. This is a good place to study how zstd parses entropy tables before actual block decode.
