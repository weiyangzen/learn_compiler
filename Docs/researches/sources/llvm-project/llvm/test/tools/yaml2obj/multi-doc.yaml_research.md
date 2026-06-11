# Research: sources/llvm-project/llvm/test/tools/yaml2obj/multi-doc.yaml

Source group: `group-007195-52126f867ddc`
Grouped report: `Docs/researches/groups/group-007195-52126f867ddc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/multi-doc.yaml`
Purpose: validates multi-document input and `--docnum=N` selection across both ELF and COFF documents, plus the out-of-range error path. Integration uses `llvm-readobj` on selected outputs; study note: this is about document dispatch rather than per-format semantics.
