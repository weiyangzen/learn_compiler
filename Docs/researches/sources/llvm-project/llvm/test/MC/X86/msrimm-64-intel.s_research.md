# Research: sources/llvm-project/llvm/test/MC/X86/msrimm-64-intel.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/msrimm-64-intel.s`
Purpose: Intel-syntax mirror for immediate MSR forms, checking `rdmsr r9, 123` and `wrmsrns 123, r9`. Important config is the Intel parser/printer pipeline. Integration role: syntax-parity for the same feature; risk is operand-order mismatch between dialects.
