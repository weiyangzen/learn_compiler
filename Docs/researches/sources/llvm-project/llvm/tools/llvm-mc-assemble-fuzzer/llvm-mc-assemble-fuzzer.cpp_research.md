# Research: sources/llvm-project/llvm/tools/llvm-mc-assemble-fuzzer/llvm-mc-assemble-fuzzer.cpp

Source group: `group-007205-f658d4158197`
Grouped report: `Docs/researches/groups/group-007205-f658d4158197_research.md`

## `sources/llvm-project/llvm/tools/llvm-mc-assemble-fuzzer/llvm-mc-assemble-fuzzer.cpp`
- Purpose: fuzz harness that feeds arbitrary bytes as assembly source into LLVM MC assembly parsing/streaming for a selected target.
- Important symbols/config: target-selection flags `-triple`, `-mcpu`, `-mattr`, `-insn-limit`, `-filetype`; `LLVMFuzzerInputBuffer`; `AssembleInput`; `LLVMFuzzerInitialize` rebuilds `argv` so libFuzzer sees only fuzzer args.
- Dependencies: target registry, MC parser/streamer/backend/object writer infrastructure, target option flags, host triple/feature helpers.
- Integration role: initializes all target infos/MCs/asm parsers, derives subtarget features, builds a per-input `SourceMgr`/`MCContext`/streamer stack, and runs `MCAsmParser`.
- Risks: `InsnLimit` is declared but unused in assembly path; object-file mode writes to `"-"`/buffered stream infrastructure just to exercise code paths; many failures call `abort`, which is fine for fuzzing but not graceful.
- Study notes: input bytes are treated as textual assembly, not encoded instructions; `ModifiedArgv` filtering is the key libFuzzer integration trick.
