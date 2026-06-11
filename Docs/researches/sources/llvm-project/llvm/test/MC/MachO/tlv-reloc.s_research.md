# Research: sources/llvm-project/llvm/test/MC/MachO/tlv-reloc.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/tlv-reloc.s`
Purpose: tests Mach-O TLV access relocation generation from code using `_a@TLVP(%rip)`. Important symbols/configuration: `.tdata`, `.tlv`, exported `_a` and `_foo`, undefined `__tlv_bootstrap`, one `X86_64_RELOC_TLV` in `__text`, plus unsigned relocations inside `__thread_vars`. Integration role: validates front-end syntax to backend relocation mapping for TLV code references; risk is emitting plain RIP relocations instead of TLV relocations or corrupting thread-variable records.
