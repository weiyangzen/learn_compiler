# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/partial-reg-update-7.s

Source group: `group-007087-99fbc73654ce`
Grouped report: `Docs/researches/groups/group-007087-99fbc73654ce_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/partial-reg-update-7.s`
Pipeline example for repairing byte-register state with `movzbl %al,%eax`, followed by shift/multiply/compare on a clean full-width register. Integration role is to show zero-extension as the dependency-breaking fix for partial-register hazards; risk: `sete %r9b` is unrelated setup noise, not the repaired register.
