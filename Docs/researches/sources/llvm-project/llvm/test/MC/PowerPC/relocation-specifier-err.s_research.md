# Research: sources/llvm-project/llvm/test/MC/PowerPC/relocation-specifier-err.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/relocation-specifier-err.s`
Purpose: negative test for unsupported PowerPC relocation-specifier usage. Important invalid forms are `bl foo@toc`, `addi ... foo@plt`, `paddi ... foo@toc`, `ld %r5, p_end - .(%r5)`, and `.quad foo@toc`. Integration role: keeps diagnostics strict so unsupported modifier/instruction combinations do not silently misassemble. Risk/study note: each line exercises a different operand context, so the same error text masks different validator paths.
