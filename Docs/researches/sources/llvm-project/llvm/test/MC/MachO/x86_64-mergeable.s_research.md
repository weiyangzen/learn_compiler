# Research: sources/llvm-project/llvm/test/MC/MachO/x86_64-mergeable.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/x86_64-mergeable.s`
Purpose: verifies relocation target choice for mergeable sections: plain `S` uses a section relocation, while `S + K` uses a symbol relocation. Important symbols/configuration: mergeable `__literal4` and `__cstring`, data references to `L0`, `L0+1`, `L1`, and `L1+1`, and expanded relocation printing. Integration role: guards Mach-O mergeable-section relocation semantics; risk is losing the symbol-vs-section distinction that consumers rely on.
