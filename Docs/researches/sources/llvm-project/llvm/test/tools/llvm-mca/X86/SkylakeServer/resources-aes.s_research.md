# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-aes.s

Source group: `group-007147-4bcda01237f9`
Grouped report: `Docs/researches/groups/group-007147-4bcda01237f9_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-aes.s`
- Purpose: validates SKX `llvm-mca` modeling for AES-NI instructions: encrypt/decrypt rounds, inverse mix-columns, and key generation assist.
- Important configuration: `llvm-mca ... -mcpu=skylake-avx512 -instruction-tables`. The check matrix covers register and memory forms for `aesdec`, `aesdeclast`, `aesenc`, `aesenclast`, `aesimc`, and `aeskeygenassist`.
- Dependencies/integration: tied to X86 crypto instruction scheduling/resource entries and to FileCheck’s printed instruction spellings. It gives targeted coverage for an instruction family with non-generic execution behavior.
- Risks: `aeskeygenassist` is much heavier than the round ops, so scheduling-model changes there could meaningfully affect crypto throughput estimates. Memory forms also verify added load cost; if load folding behavior changes, many assertions move together.
- Study notes: the round instructions are modeled uniformly at 1 uop / latency 4 for reg forms and +1 load uop for memory forms. `aesimc` is slower and `aeskeygenassist` is the standout heavy instruction with large port-0/5 pressure, which matches its role as a more complex transform rather than a single round primitive.
