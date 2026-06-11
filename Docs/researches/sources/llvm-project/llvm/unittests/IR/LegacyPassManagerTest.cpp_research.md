# Research: sources/llvm-project/llvm/unittests/IR/LegacyPassManagerTest.cpp

Source group: `group-007248-0ce7d16479ed`
Grouped report: `Docs/researches/groups/group-007248-0ce7d16479ed_research.md`

## `sources/llvm-project/llvm/unittests/IR/LegacyPassManagerTest.cpp`
- Purpose: exercises legacy pass manager scheduling, invalidation/rerun behavior, pass initialization/finalization/releaseMemory lifecycles, optional-pass gating, and call graph mutation inside SCC passes.
- Important symbols/configuration: simple module passes (`ModuleNDNM`, `ModuleNDM`, `ModuleNDM2`, `ModuleDNM`), generic harnesses (`PassTestBase`, `PassTest`), concrete pass kinds (`CGPass`, `FPass`, `LPass`), on-the-fly analysis test (`OnTheFlyTest`), `CustomOptPassGate`, synthetic IR factory `makeLLVMModule()`, and `CallbackCallsModifierPass` which clones callback calls and updates `CallGraph`.
- Dependencies: `llvm/IR/LegacyPassManager.h`, call graph and loop pass infrastructure, `OptBisect` gate support, asm parser, and pass-registration macros (`INITIALIZE_PASS*`) at file end. The module builder hardcodes data layout/triple and constructs SCC/loop shapes explicitly.
- Integration role: regression coverage for the old pass manager’s source-level compatibility and execution model, including analysis preservation, invalidation, per-IR-unit lifecycle callbacks, and call graph consistency after call-site replacement.
- Risks: tests rely on static counters and pass IDs, so they assume isolated process-local execution; `makeLLVMModule()` is handcrafted and tightly coupled to expected SCC/loop counts; this only covers legacy PM behavior, so passing here says nothing about the new pass manager.
- Study notes: `CallbackCallsModifierPass` is the most instructive piece for real integrations: it finds callback callees via `AbstractCallSite`, clones the `CallBase`, updates the caller node with `replaceCallEdge`, then swaps uses and erases the old call.
