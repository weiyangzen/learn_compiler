# Research: sources/llvm-project/llvm/test/MC/X86/apx/imul-intel.s

Source group: `group-006962-9a4c16cb3a54`
Grouped report: `Docs/researches/groups/group-006962-9a4c16cb3a54_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/imul-intel.s`
- Purpose: Intel-syntax companion for the full APX `imul` matrix, covering the same immediate/unary/binary/ternary forms and `{nf}` support.
- Important details: Intel order makes the APX extensions especially visible (`imul r9, qword ptr [...], 123456`, `imul r9, r9, qword ptr [...]`), so this file strongly validates parser form resolution. Integration-wise it protects the most overloaded integer-multiply syntax path in the Intel front end; study note is that comparing it with the AT&T file clarifies which operands are true destinations.
