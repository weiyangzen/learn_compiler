# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-mca/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/llvm-mca/BUILD.gn`
Purpose: builds `llvm-mca`. Key symbols: deps on MC/MCParser/MCA/Support plus all-target asm parsers/descs/disassemblers/infos/MCAs; sources include region/pipeline printer and many `Views/*`. Integration: microarchitecture analysis CLI. Risks/study: view architecture is separate from generic MCA engine.
