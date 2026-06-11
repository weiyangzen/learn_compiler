# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXInstrFormats.td

Source group: `group-006542-51305c61c7c3`
Grouped report: `Docs/researches/groups/group-006542-51305c61c7c3_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXInstrFormats.td`
- Purpose: defines the base TableGen instruction format class `NVPTXInst`, which all NVPTX instruction records inherit from.
- Important symbols/configuration: `NVPTXInst<outs, ins, asmstr, pattern>` extends `Instruction`, sets `Namespace = "NVPTX"`, wires `OutOperandList`, `InOperandList`, `AsmString`, and `Pattern`, and introduces target-specific flag fields: `IsLoad`, `IsStore`, `IsTex`, `IsSust`, `IsSurfTexQuery`, `IsTexModeUnified`, and `IsSuld`.
- ABI/binary-tooling relevance: the file documents exact `TSFlags` bit packing for those semantic flags, including `IsSuld` occupying bits `8...7` as `log2(vector_size) - 1`. Consumers in generated code or backend analyses rely on this layout staying stable.
- Dependencies: pure TableGen layer, but it underpins `NVPTXInstrInfo.td` and any generated `NVPTXGenInstrInfo` artifacts.
- Integration role: this is the common metadata substrate for the NVPTX instruction set description. Higher-level instruction definitions attach memory/image semantics through these fields, and C++ backend code can query them through generated `TSFlags` accessors.
- Risks/study notes: despite being short, this file is schema-critical. Changing TSFlag bit assignments or `IsSuld` encoding would silently desynchronize generated instruction metadata from C++ consumers. Study this first before reading the large instruction-definition file.
