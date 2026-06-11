# Research: sources/llvm-project/llvm/test/tools/llvm-ml/proc_frame.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/proc_frame.asm`
Purpose: tests x64 `PROC FRAME` and SEH directive lowering. Important symbols/configuration: `.pushreg`, `.setframe`, `.allocstack`, `.endprolog`, and expected `.seh_*` output wrapped in `.seh_proc/.seh_endproc`. Dependencies/integration: x64 Windows unwind metadata emission. Risks/study notes: ABI-relevant test; these directives must lower exactly for unwinder correctness.
