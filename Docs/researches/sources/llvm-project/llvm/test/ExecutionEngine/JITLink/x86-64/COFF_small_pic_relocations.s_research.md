# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_small_pic_relocations.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_small_pic_relocations.s`
Purpose: small but representative COFF x86-64 relocation suite. It checks `REL32` to local function/data (`callq`, `leaq`) and `ADDR64` via `.quad named_data`; `named_func`/`named_data` are local anchors. Integration role: validates standard fixup decoding under Windows COFF with x86 relaxations disabled. Risk: does not cover externals or stubs.
