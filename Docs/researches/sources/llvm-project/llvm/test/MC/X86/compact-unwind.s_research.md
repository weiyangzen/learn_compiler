# Research: sources/llvm-project/llvm/test/MC/X86/compact-unwind.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/compact-unwind.s`
Purpose: positive compact-unwind encoding test for several stack-frame shapes on Darwin. Important symbols/config: `_test0` expects stack-indirect encoding `0x03056804`, `_test1` expects stack-immediate `0x02360804`, and `_testrax` checks `pushq %rax` is treated as stack adjustment `0x02020000`. Integration role: validates mapping from CFI/prologue patterns to concrete `__compact_unwind` bitfields; risk/study note: enabled with `-emit-compact-unwind-non-canonical=true`, so it explicitly targets non-canonical but accepted forms.
