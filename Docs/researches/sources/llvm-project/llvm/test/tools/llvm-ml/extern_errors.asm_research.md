# Research: sources/llvm-project/llvm/test/tools/llvm-ml/extern_errors.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/extern_errors.asm`
Purpose: negative tests for malformed `extern` declarations and type misuse at instruction sites. Important symbols/configuration: missing name, missing type, unknown type, then width-invalid loads (`mov bx, foo1`, `mov bl, bar1`). Dependencies/integration: combines directive parsing with operand typing. Risks/study notes: proves external symbol type annotations are enforced later, not just parsed.
