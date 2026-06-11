# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVLandingPadSetup.cpp

Source group: `group-006572-56536dd05a32`
Grouped report: `Docs/researches/groups/group-006572-56536dd05a32_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVLandingPadSetup.cpp`
- Purpose: machine pass that inserts landing-pad label setup before indirect control-flow instructions when branch protection requires it.
- Important symbols: `RISCVLandingPadSetup` pass, use of external `PreferredLandingPadLabel`, and insertion of `LUI X7, Label` before `PseudoBRIND`, `PseudoCALLIndirect`, `PseudoTAILIndirect`.
- Dependencies/config: requires `RISCVMachineFunctionInfo::hasCFProtectionBranch()` and validates the CLI-provided label as unsigned 20-bit; pass preserves CFG.
- Integration role: late machine-function fixup for control-flow integrity / landing-pad conventions, adding an implicit-kill use of `X7` to the protected indirect branch/call/tail pseudo.
- Risks/study notes: zero label is treated as a no-op because `Zicfilp` does not check `X7` for zero; only fixed labels are supported, and the pass mutates every matching indirect op in the function.
