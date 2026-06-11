# Research: sources/llvm-project/llvm/lib/Transforms/Coroutines/CMakeLists.txt

Source group: `group-006642-753262ed83ee`
Grouped report: `Docs/researches/groups/group-006642-753262ed83ee_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Coroutines/CMakeLists.txt`
- Purpose: builds the `LLVMCoroutines` component library from the coroutine transform implementation set.
- Important configuration: sources include early lowering, cleanup, split, frame construction, elision, annotation-driven elision, spill/materialization helpers, and suspend-crossing analysis. Depends on `intrinsics_gen` and `LLVMAnalysis`. Links `Analysis`, `Core`, `IPO`, `Scalar`, `Support`, `TransformUtils`, `TargetParser`.
- Integration role: groups the full coroutine lowering stack into one component consumed by pass registration and pipelines.
- Risks: the library spans CGSCC, module, and function passes; dependency drift here would break build/linking quickly.
- Study notes: file list is a good high-level roadmap of the coroutine lowering phases.
