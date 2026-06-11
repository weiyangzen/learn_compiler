# Research: sources/llvm-project/llvm/test/MC/AMDGPU/mtbuf.s

Source group: `group-006899-af274a5bde2f`
Grouped report: `Docs/researches/groups/group-006899-af274a5bde2f_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/mtbuf.s`
Purpose: exhaustive MC test coverage for MTBUF `tbuffer_*format*` syntax, especially legacy `dfmt:`/`nfmt:` operands and newer symbolic `format:` forms. Important symbols/configuration: `SICI`, `VI`, `GCN-ERR`, `SICI-ERR`, `VI-ERR` prefixes split expected encodings and diagnostics across Tahiti/Bonaire/Tonga; local symbols `dfmt`, `nfmt`, `MAXVAL` exercise expression parsing. Dependencies/integration: drives `llvm-mc` assembly, encoding display, and error printing through `FileCheck`, so it validates both parser normalization and final opcode bit layout. Risks/study notes: this file is a dense compatibility matrix covering omitted commas, optional operands, default values, register classes like `ttmp`, subtarget-only formats such as `BUF_NUM_FORMAT_SNORM_OGL`/`RESERVED_6`, and duplicate-format diagnostics; if MTBUF parsing changes, this is a primary regression surface.
