# Research: sources/llvm-project/llvm/test/MC/AMDGPU/user-sgpr-count.s

Source group: `group-006900-d99ef589ccc9`
Grouped report: `Docs/researches/groups/group-006900-d99ef589ccc9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/user-sgpr-count.s`
- Purpose: Positive coverage for implied and explicit `.amdhsa_user_sgpr_count` computation, plus kernarg preload metadata.
- Important symbols/config: Shows how enabling user SGPR features contributes to implied counts (`private_segment_buffer`, `queue_ptr`, `kernarg_segment_ptr`, etc.); explicit counts can exceed implied counts.
- Dependencies: AMDHSA metadata logic, target feature string emission via `.amdgcn_target`.
- Integration role: Defines how assembler synthesizes or preserves user SGPR counts in code object metadata.
- Risks: Count derivation is ABI-sensitive; preload directives combine with SGPR counts and kernarg sizes, so partial validation bugs can slip through if only one dimension changes.
- Study notes: Compare the “all enabled” kernel (`15`) with smaller subsets to understand the count model.
