# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCCTRLoopsVerify.cpp

Source group: `group-006546-975df2f114e5`
Grouped report: `Docs/researches/groups/group-006546-975df2f114e5_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCCTRLoopsVerify.cpp`
- Purpose: debug-only verifier pass (`#ifndef NDEBUG`) that checks generated CTR loops are still dominated by an initializing `MTCTRloop`/`MTCTR8loop` without intervening CTR clobbers.
- Important symbols/configuration: `clobbersCTR` inspects explicit defs and regmasks; `verifyCTRBranch` walks backward through the current block and predecessor graph until it finds the loop-init pseudo or a clobber; `runOnMachineFunction` only checks reachable blocks and scans terminators for `BDNZ`/`BDZ`.
- Integration role: sanity-checks the interaction between hardware-loop formation and later PPC loop lowering in debug builds.
- Dependencies: `MachineDominatorTreeWrapperPass`, MIR traversal utilities, PPC opcode definitions.
- Risks: absent in release builds, so it only catches backend bugs during assertions-enabled testing. The verifier is tied to the pseudo-op convention that successful CTR-loop lowering leaves `MTCTRloop` pseudos but converts the branch side to `BDNZ`/`BDZ`.
- Study notes: useful mainly as executable documentation of the backend’s CTR-loop validity rules.
