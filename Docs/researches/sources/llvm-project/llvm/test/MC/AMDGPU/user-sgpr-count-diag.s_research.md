# Research: sources/llvm-project/llvm/test/MC/AMDGPU/user-sgpr-count-diag.s

Source group: `group-006900-d99ef589ccc9`
Grouped report: `Docs/researches/groups/group-006900-d99ef589ccc9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/user-sgpr-count-diag.s`
- Purpose: Negative tests for `.amdhsa_user_sgpr_count` validation against implied SGPR usage and kernarg preload bounds.
- Important symbols/config: `.amdhsa_kernel` metadata directives, especially `queue_ptr`, `kernarg_preload_*`, `kernarg_size`, `accum_offset`, `next_free_*`.
- Dependencies: AMDHSA metadata assembler/parser and semantic validator for code object v4.
- Integration role: Guards code object metadata correctness before object emission; these are launch-ABI constraints, not instruction issues.
- Risks: Incorrect implied-count logic or preload bound checks can produce invalid kernels that only fail later at runtime/tooling stages.
- Study notes: The diagnostics are emitted at `.end_amdhsa_kernel`, meaning validation is deferred until kernel metadata is complete.
