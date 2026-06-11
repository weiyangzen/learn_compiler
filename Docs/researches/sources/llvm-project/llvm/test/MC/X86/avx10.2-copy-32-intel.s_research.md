# Research: sources/llvm-project/llvm/test/MC/X86/avx10.2-copy-32-intel.s

Source group: `group-006969-6075bf2d5a61`
Grouped report: `Docs/researches/groups/group-006969-6075bf2d5a61_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx10.2-copy-32-intel.s`
- Purpose: Intel-syntax version of the 32-bit copy tests for `vmovd` and `vmovw`.
- Important configuration: `-triple i386 -x86-asm-syntax=intel -output-asm-variant=1 --show-encoding`.
- Important symbols: same load/store forms, but Intel syntax makes memory width explicit via `dword ptr` and `word ptr`.
- Coverage pattern: checks both source-from-memory and destination-to-memory spellings, with identical addressing stress cases to the AT&T file.
- Dependencies/integration role: parser/front-end coverage for Intel memory-operand sizing and correct emission of VEX vs EVEX encodings.
- Risks/study notes: the file is straightforward but valuable because `vmovd` and `vmovw` differ in both encoding family and operand size; parser ambiguity bugs would likely surface here first.
