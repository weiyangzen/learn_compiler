# Research: sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanVerifier.h

Source group: `group-006703-8febe1c517d3`
Grouped report: `Docs/researches/groups/group-006703-8febe1c517d3_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanVerifier.h`
- **Purpose:** Declares the public VPlan verification entrypoint.
- **Important symbol:** `verifyVPlanIsValid(const VPlan &Plan)` is exported with `LLVM_ABI_FOR_TEST`, indicating both production use and test visibility.
- **Documented invariant scope:** The header emphasizes region/block structural consistency plus phi-like recipe placement at block start, with `VPBlendRecipe` noted as a current exception.
- **Integration role:** Lightweight API boundary used by transformation code, especially pass wrappers that optionally validate after every VPlan pass.
- **Study notes:** The header is intentionally narrow; most actual invariants live in the `.cpp`, so reading both together is necessary to understand what “valid VPlan” currently means.
