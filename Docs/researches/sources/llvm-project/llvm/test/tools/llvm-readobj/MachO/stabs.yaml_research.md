# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/MachO/stabs.yaml

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/MachO/stabs.yaml`
- Purpose/integration: Mach-O stabs symbol dump regression, especially for `N_OSO` where `n_sect` is repurposed and should not be misinterpreted as a section index.
- Key/risk/study: the symbol list includes `N_SO`, `N_OSO`, `N_BNSYM`, `N_FUN`, and `N_ENSYM`; the main risk here is over-decoding stabs fields using ordinary external-symbol rules.
