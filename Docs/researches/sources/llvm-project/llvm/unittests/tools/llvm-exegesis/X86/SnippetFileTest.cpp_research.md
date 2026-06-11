# Research: sources/llvm-project/llvm/unittests/tools/llvm-exegesis/X86/SnippetFileTest.cpp

Source group: `group-007272-7beead384e4c`
Grouped report: `Docs/researches/groups/group-007272-7beead384e4c_research.md`

## `sources/llvm-project/llvm/unittests/tools/llvm-exegesis/X86/SnippetFileTest.cpp`
- Verifies assembly snippet parsing plus exegesis directives for register defs, live-ins, memory definitions/mappings, explicit snippet address, and loop register selection.
- Important APIs/symbols: `readSnippets`, `BenchmarkCode`, directive prefixes like `LLVM-EXEGESIS-DEFREG`, `-LIVEIN`, `-MEM-DEF`, `-MEM-MAP`, `-SNIPPET-ADDRESS`, `-LOOP-REGISTER`.
- Integration role: parser contract for user-supplied snippet files. Risks are directive syntax strictness and dependence on assembler tolerating unrelated directives (`.cv_fpo_proc` test).
