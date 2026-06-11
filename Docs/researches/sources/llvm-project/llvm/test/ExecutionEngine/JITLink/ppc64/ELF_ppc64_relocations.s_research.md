# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/ppc64/ELF_ppc64_relocations.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/ppc64/ELF_ppc64_relocations.s`
Purpose: very broad PPC64 ELF relocation suite spanning TOC-relative addressing, REL24 call stubs, NOTOC stubs, PCREL34, ADDR14/16/64, REL16, GOT PCREL34, and TLSGD PCREL34. Important symbols include `test_rel16`, `test_tocrel16`, `test_external_call`, `test_external_call_notoc`, `reloc_pcrel34`, `reloc_addr16`, `reloc_got_pcrel34`, and external synthetic addresses. Risk/study note: this is the PPC64 ABI reference test and its TOC/stub assumptions are easy to break with calling-convention changes.
