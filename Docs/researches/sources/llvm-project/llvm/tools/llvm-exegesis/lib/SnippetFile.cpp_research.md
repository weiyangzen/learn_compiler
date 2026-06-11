# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/SnippetFile.cpp

Source group: `group-007203-28c94fbe98dd`
Grouped report: `Docs/researches/groups/group-007203-28c94fbe98dd_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/SnippetFile.cpp`
- Purpose: parses an asm snippet file into one `BenchmarkCode`, using normal MC asm parsing plus `LLVM-EXEGESIS-*` comment directives as metadata.
- Important symbols: `BenchmarkCodeStreamer` captures `emitInstruction()` output and `HandleComment()` annotations for `DEFREG`, `LIVEIN`, `MEM-DEF`, `MEM-MAP`, `SNIPPET-ADDRESS`, and `LOOP-REGISTER`; `readSnippets()` wires `MemoryBuffer`, `SourceMgr`, `MCContext`, `MCAsmParser`, and target asm parser together.
- Dependencies: tightly coupled to `LLVMState`, `ExegesisTarget`, LLVM MC parser/streamer infrastructure, and `BenchmarkCode`/`RegisterValue`/`MemoryValue` structures from exegesis.
- Integration role: this is the file-backed path used by `llvm-exegesis` when `--snippets-file` is supplied; it also seeds `LoopRegister` from the target default before comment overrides.
- Risks: several directive parsers use `std::stol` with no local error handling; `MEM-DEF` odd-byte validation prints an error but does not increment `InvalidComments` or abort that directive; Linux page-size validation is platform-conditional, so behavior differs across hosts.
- Study notes: the parser only returns a single-element `std::vector<BenchmarkCode>` today, so multi-snippet files are not implemented here.
