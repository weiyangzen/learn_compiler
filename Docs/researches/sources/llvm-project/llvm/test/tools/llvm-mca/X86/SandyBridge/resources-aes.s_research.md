# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SandyBridge/resources-aes.s

Source group: `group-007131-0c199f9afded`
Grouped report: `Docs/researches/groups/group-007131-0c199f9afded_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SandyBridge/resources-aes.s`
- Purpose: Sandy Bridge `llvm-mca` resource-model test for AES-NI instructions.
- Important configuration: switches CPU family to `-mcpu=sandybridge` and uses `-instruction-tables`; unlike the other files, the resource names are Sandy Bridge ports (`SBPort0/1/4/5/23`).
- Important symbols/data: instruction corpus is the AES-NI set: `aesdec`, `aesdeclast`, `aesenc`, `aesenclast`, `aesimc`, `aeskeygenassist`, each with register and memory variants where legal.
- Dependencies/integration: depends on AES-NI instruction parsing/printing and the Sandy Bridge port model used by llvm-mca.
- Integration role: locks down port usage for AES rounds and key expansion, especially the balance between execution ports and load ports for memory forms.
- Risks: AES instructions have distinctive multi-port pressure patterns, so backend scheduler refactors can easily perturb these exact fractions. `aeskeygenassist` has unusual reciprocal throughput numbers (`3.67`/`3.33`), making it especially sensitive to modeling changes.
- Study notes:
  - Round instructions (`aesenc/aesdec` and last-round variants) are 2 uOps register-only, 3 with memory, and concentrate pressure on `SBPort5` plus ports 0/1.
  - `aesimc` is slower and entirely port-5-centric.
  - `aeskeygenassist` is modeled as single-uop but with poor throughput, indicating a specialized execution bottleneck rather than high front-end cost.
