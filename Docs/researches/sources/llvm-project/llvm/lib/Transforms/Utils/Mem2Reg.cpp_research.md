# Research: sources/llvm-project/llvm/lib/Transforms/Utils/Mem2Reg.cpp

Source group: `group-006693-d69862c51cf6`
Grouped report: `Docs/researches/groups/group-006693-d69862c51cf6_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/Mem2Reg.cpp`
Purpose: pass wrapper around `PromoteMemToReg`, repeatedly promoting entry-block allocas to SSA registers.

Important symbols/configuration:
- `promoteMemoryToRegister` scans the entry block up to the terminator, collects promotable `AllocaInst`s via `isAllocaPromotable`, calls `PromoteMemToReg`, and repeats until no candidates remain.
- Tracks `NumPromoted`.
- New PM `PromotePass` preserves CFG analyses on change; legacy pass requires `AssumptionCacheTracker` and `DominatorTreeWrapperPass`.

Dependencies:
- `PromoteMemToReg`, `DominatorTree`, `AssumptionCache`.

Integration role:
- Canonical utility pass exposing mem2reg promotion as a standard transform.

Risks:
- Only entry-block allocas are considered, matching mem2reg expectations; non-entry or non-promotable allocas are untouched.
- The repeated scan loop implies promotion can expose new promotable allocas in the same function.

Study notes:
- The file is intentionally thin; most substantive behavior lives in `PromoteMemToReg`.
- Useful as the reference for pass manager wiring and preservation guarantees, not for the SSA construction algorithm itself.
