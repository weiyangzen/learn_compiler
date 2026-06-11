# Research: sources/llvm-project/llvm/tools/llvm-c-test/disassemble.c

Source group: `group-007198-46a883e3b5a9`
Grouped report: `Docs/researches/groups/group-007198-46a883e3b5a9_research.md`

## `sources/llvm-project/llvm/tools/llvm-c-test/disassemble.c`
Purpose: implements `--disassemble`, parsing stdin lines into triple/features/bytes and printing decoded instructions. Important symbols: `pprint`, `do_disassemble`, `handle_line`, and the initializers `LLVMInitializeAllTargetInfos/MCs/Disassemblers`. Dependencies: LLVM C disassembler and target APIs plus `llvm_tokenize_stdin`. Integration role: simple integration test for the disassembler C API over user-supplied byte streams. Risks/study notes: input buffer is capped at 128 bytes per line; undecodable bytes advance one byte at a time with `???`, which is useful for robustness but not for precise error reporting.
