# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/frecpx.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/frecpx.s`
Purpose: positive encode/decode tests for predicated `frecpx` across `.h/.s/.d` plus legal MOVPRFX pairings. Important configuration still uses `+sve`/`+sme`, so the accepted forms here are the older `/m` variants. Integration role: guards opcode bytes, predicated unary printing, and MOVPRFX legality. Risks/study notes: compare with diagnostics to understand that only certain predicate decorators are accepted.
