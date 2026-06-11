# Research: sources/llvm-project/llvm/test/tools/llvm-symbolizer/basenames.s

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/basenames.s`
Purpose: Test for path basename formatting in symbolizer output.

Important symbols/configuration: One `nop` at label `foo`; RUN lines compare `--basenames`/`-s` versus default full-path output.

Dependencies: `llvm-mc`, `llvm-symbolizer`, `FileCheck`.

Integration role: CLI-formatting test, not symbol-resolution complexity.

Risks: Path separator regex in checks must work cross-platform.

Study notes: The interesting part is the FileCheck expectations, not the assembly body.
