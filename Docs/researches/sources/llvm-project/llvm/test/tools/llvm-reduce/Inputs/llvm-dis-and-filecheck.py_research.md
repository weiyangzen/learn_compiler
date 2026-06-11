# Research: sources/llvm-project/llvm/test/tools/llvm-reduce/Inputs/llvm-dis-and-filecheck.py

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-reduce/Inputs/llvm-dis-and-filecheck.py`
Purpose: Disassemble bitcode and pipe the IR into `FileCheck`.

Important symbols/configuration: CLI is `llvm-dis`, `FileCheck`, then FileCheck args, then bitcode file. Runs `llvm-dis --preserve-ll-uselistorder -o <bc>.ll`; if `<bc>.ll.0` exists, switches to that filename before checking.

Dependencies: External `llvm-dis`, `FileCheck`; Python `os`, `subprocess`.

Integration role: Interestingness helper for bitcode-oriented reduction tests where structural preservation of use-list order matters.

Risks: Same stderr/stdout issue as above: process output is not captured. The `.0` fallback is specialized behavior likely tied to disassembler naming conflicts and could hide unexpected output naming.

Study notes: Unlike the assembler helper, FileCheck reads from stdin here, so the disassembled text is the match surface.
