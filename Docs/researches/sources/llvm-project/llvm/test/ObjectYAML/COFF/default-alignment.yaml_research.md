# Research: sources/llvm-project/llvm/test/ObjectYAML/COFF/default-alignment.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/COFF/default-alignment.yaml`
Purpose: checks default alignment handling when YAML omits an explicit COFF section alignment. Important config is a single `.rdata` section with `IMAGE_SCN_CNT_INITIALIZED_DATA|IMAGE_SCN_MEM_READ` and byte `01`, and the expected `obj2yaml` output must preserve the section without adding noise. Study note: this is about writer defaults/canonicalization rather than relocation or symbol semantics.
