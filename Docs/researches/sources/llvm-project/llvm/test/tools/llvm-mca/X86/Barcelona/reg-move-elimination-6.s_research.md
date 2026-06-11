# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/reg-move-elimination-6.s

Source group: `group-007087-99fbc73654ce`
Grouped report: `Docs/researches/groups/group-007087-99fbc73654ce_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/reg-move-elimination-6.s`
Combines an eliminated zero idiom on `%rsi`, a live arithmetic chain on `%rcx`, and a final `movl %esi,%ecx` to check that a renamed zero source can overwrite a busy destination alias correctly. Risk is alias confusion between `%esi/%rsi` and `%ecx/%rcx`; this is really a mixed live-range and rename test.
