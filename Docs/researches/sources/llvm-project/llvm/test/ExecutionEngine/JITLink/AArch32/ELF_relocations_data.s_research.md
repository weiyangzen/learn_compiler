# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch32/ELF_relocations_data.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch32/ELF_relocations_data.s`
Purpose: broad ELF data-relocation suite for AArch32, covering absolute, relative, GOT_PREL, TARGET1, and `.ARM.exidx`/`PREL31`. Important symbols are `abs32`, `rel32`, `target1_abs32`, `got_prel`, `prel31`, and external `target`; integration role is validating both raw memory contents and special unwind-section semantics. Study note: this is one of the denser ABI tests because it mixes ordinary data fixups with ARM EH metadata.
