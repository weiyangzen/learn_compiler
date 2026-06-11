# Research: sources/llvm-project/llvm/test/MC/X86/apx/andn-intel.s

Source group: `group-006961-f27b7a201686`
Grouped report: `Docs/researches/groups/group-006961-f27b7a201686_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/andn-intel.s`
- Purpose: Intel-syntax version of the APX `andn` coverage.
- Important details: same cases as AT&T, expressed as `andn dst, src1, src2/mem`; explicit `dword ptr` and `qword ptr` typing is required for memory forms.
- Integration/risk/study notes: primarily syntax parity; compare against the AT&T file to understand operand-role mapping for an already-ternary instruction.
