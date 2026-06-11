# Research: sources/llvm-project/llvm/lib/Transforms/IPO/CalledValuePropagation.cpp

Source group: `group-006645-7805dfa68b0a`
Grouped report: `Docs/researches/groups/group-006645-7805dfa68b0a_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/CalledValuePropagation.cpp`
- Purpose: propagates small sets of possible function targets through SSA/memory/returns and attaches `!callees` metadata to indirect calls.
- Important symbols/configuration: hidden cap `-cvp-max-functions-per-value` (default `4`); `IPOGrouping` distinguishes register/return/memory states; `CVPLatticeVal` models `Undefined`, `FunctionSet`, `Overdefined`, `Untracked`; `CVPLatticeFunc` customizes `SparseSolver`.
- Dependencies/integration: built on `Analysis/SparsePropagation.h`, `ValueLatticeUtils`, `MDBuilder`, and interprocedural tracking helpers such as `canTrackArgumentsInterprocedurally`, `canTrackReturnsInterprocedurally`, and `canTrackGlobalVariableInterprocedurally`. `runCVP()` collects indirect calls during solve, then writes `LLVMContext::MD_callees`.
- Risks/study notes: analysis is intentionally narrow: only a few instruction kinds are modeled, global-memory tracking only handles direct `GlobalVariable` operands, and larger target sets collapse to overdefined. The pass currently returns `PreservedAnalyses::all()` even after mutating metadata, so study whether metadata-only mutation is intentionally treated as preserved here.
