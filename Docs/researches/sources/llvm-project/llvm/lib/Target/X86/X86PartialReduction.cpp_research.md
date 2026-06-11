# Research: sources/llvm-project/llvm/lib/Target/X86/X86PartialReduction.cpp

Source group: `group-006627-47c5a71550c5`
Grouped report: `Docs/researches/groups/group-006627-47c5a71550c5_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86PartialReduction.cpp`
- `Purpose:` IR-level X86 transform that recognizes horizontal reduction patterns and rewrites profitable leaves into forms SelectionDAG can lower to `pmaddwd`/related idioms or `psadbw` intrinsics.
- `Important symbols/config:` `X86PartialReduction`, `tryMAddReplacement`, `trySADReplacement`, `matchAddReduction`, `collectLeaves`, `matchVPDPBUSDPattern`, legacy and new-PM pass wrappers.
- `Dependencies:` X86 target machine/subtarget feature checks (`SSE2`, `SSE4.1`, `AVX2`, `AVX512BW`, `VNNI`), IR pattern matching, `KnownBits`/sign-bit analysis, X86 intrinsics declarations.
- `Integration role:` runs on LLVM IR after target selection decisions become relevant; transforms vector arithmetic trees so later lowering can use narrower or specialized SIMD instructions.
- `Behavioral highlights:` detects reduction pyramids ending in `extractelement 0`; avoids interfering with in-BB VNNI opportunities; can collapse abs-difference-on-zext-i8 patterns to `psadbw` intrinsics with lane splitting/recombination.
- `Risks:` pattern matching is strict and use-count sensitive; rewrites depend on target feature availability and may trade one canonical form for another that later passes must still optimize well. Cross-BB reasoning is limited to specific add/phi shapes.
- `Study notes:` start with `matchAddReduction`, then `collectLeaves`; those determine the search space before the two replacement routines apply.
