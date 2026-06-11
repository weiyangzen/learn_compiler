# Research: sources/llvm-project/llvm/lib/Transforms/Vectorize/SandboxVectorizer/Passes/PassRegistry.def

Source group: `group-006699-2d1d9ebd02ee`
Grouped report: `Docs/researches/groups/group-006699-2d1d9ebd02ee_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/SandboxVectorizer/Passes/PassRegistry.def`
- Purpose: X-macro registry for SandboxVectorizer function and region passes.
- Important symbols: `REGION_PASS` entries include `pack-reuse`, transaction passes, `bottom-up-vec`, and `load-store-vec`; `FUNCTION_PASS_WITH_PARAMS` entries include `seed-collection`, `regions-from-bbs`, and `regions-from-metadata`.
- Dependencies/configuration: intended for inclusion by pass-builder code; no include guard by design.
- Integration role: single source of truth for pass-name to class mapping in `SandboxVectorizerPassBuilder`.
- Risks/study notes: registry distinguishes region passes from function passes with params; adding a pass requires matching builder support.
