# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SLM/resources-aes.s

Source group: `group-007130-ebd0ba8761c6`
Grouped report: `Docs/researches/groups/group-007130-ebd0ba8761c6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SLM/resources-aes.s`
- Purpose: Goldmont/SLM-family AES instruction scheduling regression for `aes*`, `aesimc`, and `aeskeygenassist`.
- Important configuration: `RUN` uses `-mcpu=goldmont`; register and memory forms are paired for each opcode.
- Important symbols/data: AES round ops are modeled as `4` uOps register / `5` uOps memory with throughput `5.00`; `aesimc` and `aeskeygenassist` are slightly cheaper (`3`/`4` uOps, throughput `4.00`). Resource checks show concentration on `SLM_FPC_RSV0` with memory traffic on `SLM_MEC_RSV`.
- Dependencies: `llvm-mca`, Goldmont scheduler tables, and `FileCheck`.
- Integration role: validates crypto extension modeling on small-core Intel targets, especially whether memory forms simply add the expected MEC pressure without changing core execution placement.
- Risks/study notes: the path is under `SLM` but targets `goldmont`, so the directory is a family bucket rather than a strict CPU name. That matters when reading failures.
