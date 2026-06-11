# Research: sources/llvm-project/llvm/tools/llvm-readobj/Win64EHDumper.h

Source group: `group-007215-a9f07bad0efa`
Grouped report: `Docs/researches/groups/group-007215-a9f07bad0efa_research.md`

## `sources/llvm-project/llvm/tools/llvm-readobj/Win64EHDumper.h`
- Purpose: declares the Win64 EH dumper and its callback-based resolution context.
- Key symbols/config: `Dumper`, nested `Context`, and `SymbolResolver`; private helpers mirror the runtime-function and unwind-code printing pipeline.
- Integration, risks, study notes: isolates Win64 EH logic from the main COFF dumper. The resolver callback is the key integration seam for mapping RVAs/relocations back to symbols.
