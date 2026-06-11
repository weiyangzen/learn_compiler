# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-bmi1.s

Source group: `group-007141-ccfae7dda1d0`
Grouped report: `Docs/researches/groups/group-007141-ccfae7dda1d0_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-bmi1.s`
BMI1 scheduler coverage for `andn`, `bextr`, `blsi`, `blsmsk`, `blsr`, and `tzcnt` across 16/32/64-bit and memory/register forms. Important distinctions are `bextr` taking more uOps/latency and mixed `SPRPort00/01/06` use, while count/isolation ops mostly center on `SPRPort01` plus load ports for memory. Risk/study note: operand order differs across AT&T syntax forms, so this file is as much about instruction selection/printing as raw scheduling.
