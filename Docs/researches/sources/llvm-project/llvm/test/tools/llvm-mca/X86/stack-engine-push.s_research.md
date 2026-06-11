# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/stack-engine-push.s

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/stack-engine-push.s`
Purpose: complementary Skylake test for `pushq` stack-engine behavior. Important symbols/configuration: two iterations, `pushq` expected as 3 uOps with latency 2 and store-side pressure including port 4/7 usage, plus timeline growth from stack serialization. Dependencies/integration: validates store/update decomposition and port accounting in `llvm-mca`’s X86 model. Risks/study notes: more sensitive than `pop` because store uOps and stack updates are split across more resources; any change in push decomposition will shift most checks.
