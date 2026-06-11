# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/directive-cpu.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/directive-cpu.s`
Positive `.cpu` directive test showing `generic+...` modifiers enabling the same SVE2/SVE subextensions covered by the other directive files. Integration-wise it confirms that CPU modifiers, `.arch`, `.arch_extension`, and `-mattr` all converge on the same instruction-availability checks.
