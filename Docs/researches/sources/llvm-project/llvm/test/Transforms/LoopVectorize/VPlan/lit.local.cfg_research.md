# Research: sources/llvm-project/llvm/test/Transforms/LoopVectorize/VPlan/lit.local.cfg

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/Transforms/LoopVectorize/VPlan/lit.local.cfg`
Purpose: subtree-wide VPlan gating. Important config: `config.suffixes = [".ll"]` and unsupported unless `'asserts'` is in `config.available_features`. Dependencies/integration: VPlan tests rely on assertion-enabled builds, likely for debug-only verification/output. Risks/study notes: easy to misread failures as missing targets when the real prerequisite is assertions.
