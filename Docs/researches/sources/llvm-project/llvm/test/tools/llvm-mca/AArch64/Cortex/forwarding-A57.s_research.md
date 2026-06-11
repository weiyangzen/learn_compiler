# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/forwarding-A57.s

Source group: `group-007030-4adc437fe5d7`
Grouped report: `Docs/researches/groups/group-007030-4adc437fe5d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/forwarding-A57.s`
Purpose: regression test for Cortex-A57 forwarding behavior in `llvm-mca`, especially operand bypass timing between producer/consumer FP and ASIMD instructions. Key config is `llvm-mca -mtriple=aarch64 -mcpu=cortex-a57 -iterations=1 -timeline`, with many `LLVM-MCA-BEGIN/END` regions and `FileCheck` timeline/cycle expectations. Dependencies/integration: depends on AArch64 Cortex-A57 scheduling and forwarding tables, plus timeline rendering; each region isolates one hazard pattern. Risks/study notes: this is very model-sensitive and brittle by design; comments document which instruction families should forward and which should not, making it a good map of expected bypass classes.
