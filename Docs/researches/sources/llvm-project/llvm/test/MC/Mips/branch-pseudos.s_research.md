# Research: sources/llvm-project/llvm/test/MC/Mips/branch-pseudos.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/branch-pseudos.s`
Purpose: exhaustive positive test for signed/unsigned compare-branch pseudos and branch-likely variants. Important symbols/configuration: pseudo mnemonics like `blt`, `bleu`, `bgeul`, `bgtl` expand to `slt/sltu` plus branch, or optimized special cases like `bltz/bgez/beqz/bnez/b`; warnings are expected for always-taken cases, and fixups are consistently `fixup_Mips_PC16`. Integration role: this is the main pseudo-branch lowering reference; risk is wrong special-case folding, wrong delay-slot insertion, or wrong warning behavior.
