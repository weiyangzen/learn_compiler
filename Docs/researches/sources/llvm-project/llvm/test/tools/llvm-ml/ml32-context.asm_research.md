# Research: sources/llvm-project/llvm/test/tools/llvm-ml/ml32-context.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/ml32-context.asm`
Purpose: verifies ML32-style context directives `.386p` and `.model flat` are accepted but not emitted. Important symbols/configuration: one `mov eax, eax` after those directives, with negative checks for textual output. Dependencies/integration: compatibility parsing without backend emission. Risks/study notes: these are effectively no-op context directives in this path.
