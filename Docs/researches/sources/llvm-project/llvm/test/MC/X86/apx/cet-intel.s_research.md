# Research: sources/llvm-project/llvm/test/MC/X86/apx/cet-intel.s

Source group: `group-006961-f27b7a201686`
Grouped report: `Docs/researches/groups/group-006961-f27b7a201686_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/cet-intel.s`
- Purpose: Intel-syntax mirror for APX CET shadow-stack write instructions.
- Important details: same four mnemonics and encodings as AT&T, expressed with explicit `dword ptr`/`qword ptr` memory operands and destination-last source register order.
- Integration/risk/study notes: syntax-parity test; helpful when studying CET instruction operand order differences between Intel and AT&T syntax while keeping identical EVEX bytes.
