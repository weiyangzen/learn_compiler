# Research: sources/llvm-project/llvm/test/tools/llvm-mca/processor-resource-masks-debug.s

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/processor-resource-masks-debug.s`
Purpose: tests `llvm-mca -debug -instruction-tables` output when only processor resource masks should be printed. Important symbols/configuration: requires `asserts` and `aarch64-registered-target`, targets `apple-m1`, uses one `add`, and checks `Processor resource masks:` appears once while full `Processor resources:` does not. Dependencies/integration: validates a debug-only code path for AArch64 scheduling-table introspection without full simulation. Risks/study notes: this is formatting-sensitive and tied to exact Apple M1 resource naming/mask layout.
