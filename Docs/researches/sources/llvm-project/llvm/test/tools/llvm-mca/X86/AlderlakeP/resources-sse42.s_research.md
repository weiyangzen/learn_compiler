# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-sse42.s

Source group: `group-007084-2bd3853b7e99`
Grouped report: `Docs/researches/groups/group-007084-2bd3853b7e99_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-sse42.s`
Purpose: regression coverage for Alder Lake SSE4.2 resource modeling, especially CRC32 and string/text comparison instructions.

Important symbols/configuration: same `RUN` recipe, with instruction coverage split between scalar CRC32 variants (`b/w/l/q`, register and memory forms) and the SSE4.2 text compare instructions `pcmpestri`, `pcmpestrm`, `pcmpistri`, `pcmpistrm`, plus `pcmpgtq`.

Dependencies/integration role: this file checks two distinct model classes in LLVM’s X86 backend: simple scalar CRC instructions with uniform cost, and very complex packed-string compare instructions with high uop counts, high latency, and nontrivial port distribution. It ensures memory forms add load pressure but otherwise preserve the expected execution footprint.

Risks: the `pcmp*str*` family is a likely maintenance hotspot because these instructions have unusual semantics and are expensive in the model; any attempt to simplify or refactor their scheduling entries could break many assertions. The file is also sensitive to mnemonic and operand rendering conventions for these immediate-controlled compare instructions.

Study notes: CRC32 variants are consistently cheap (`1` uop reg form, `2` uop mem form, throughput `1.00`), while `pcmpestr*` and `pcmpistr*` are intentionally modeled as much heavier, with `pcmpestrm` reaching `9` uops. `pcmpgtq` serves as a simple packed-integer compare baseline beside the string ops.
