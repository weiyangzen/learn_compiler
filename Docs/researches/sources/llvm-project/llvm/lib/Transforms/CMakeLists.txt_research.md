# Research: sources/llvm-project/llvm/lib/Transforms/CMakeLists.txt

Source group: `group-006642-753262ed83ee`
Grouped report: `Docs/researches/groups/group-006642-753262ed83ee_research.md`

## `sources/llvm-project/llvm/lib/Transforms/CMakeLists.txt`
- Purpose: top-level transform library directory wiring.
- Important configuration: `add_subdirectory(CFGuard)` and `add_subdirectory(Coroutines)` include these transform families in the LLVM build.
- Integration role: placement shows CFGuard and Coroutines are peer transform subsystems alongside `IPO`, `Scalar`, `Vectorize`, etc.
- Risks: ordering can matter for build organization but this file itself does not encode pass pipeline order.
- Study notes: useful as a navigation root for how LLVM’s transform libraries are physically partitioned.
