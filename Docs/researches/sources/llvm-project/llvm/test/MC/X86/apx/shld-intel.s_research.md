# Research: sources/llvm-project/llvm/test/MC/X86/apx/shld-intel.s

Source group: `group-006964-5334af708e6c`
Grouped report: `Docs/researches/groups/group-006964-5334af708e6c_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/shld-intel.s`
- Purpose: Intel-syntax version of APX `shld` coverage.
- Important symbols/config: same width/count/addressing matrix as the AT&T file, but rendered as `shld dst, src, count` and `shld dstOut, dstIn, src, count` for APX forms.
- Dependencies/integration: validates Intel parsing of unusually high-arity instructions.
- Risks: high arity plus Intel destination-first order is a likely source of ambiguity bugs.
- Study notes: read together with the AT&T file to understand how LLVM normalizes APX multi-destination shift syntax across assemblers.
