# Research: sources/llvm-project/llvm/test/ObjectYAML/MachO/function_starts.yaml

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/MachO/function_starts.yaml`
Purpose: verify Mach-O `LC_FUNCTION_STARTS` emission and decoding, plus `llvm-objdump --function-starts` output. Important symbols are `LoadCommands`, `LinkEditData.FunctionStarts`, and the ARM64 executable layout tying `dataoff/datasize` to `__LINKEDIT`. Study note: this is a compact example of how ObjectYAML models linkedit metadata independently from raw opcode bytes.
